---
name: doorbell
description: 查看或持續監看誰在等你 —— GitHub 上 request review / assign / mention / 你自己 PR 的新回覆。用在使用者說「誰在等我」「有什麼要 review」「盯著收件匣」「/doorbell」時。預設列出當下清單；watch 在這個 session 掛上即時輪詢（全機只准一個）；unwatch 關掉。
---

# doorbell

doorbell **只在被呼叫的 session 作動**，不留任何跨 session 狀態：沒有 hook、
沒有旗標檔，也不會自己在新 session 掛回來。要監看就在那個 session 打 `/doorbell watch`。

**全機同時只准一個輪詢在跑。** 見下方 singleton 一節。

## 預設：現在列出來

明確呼叫一律直接查並回答。

```bash
gh api "/notifications?all=false&per_page=100" --paginate --jq \
  '.[]|select(.reason|IN("review_requested","assign","mention","team_mention","author"))
    |"- [\(.reason)] \(.repository.full_name) — \(.subject.title)\n  \(.subject.url)"'
```

`subject.url` 是 API 網址。要給人點的連結把 `api.github.com/repos/X/pulls/N`
轉成 `github.com/X/pull/N`，或用 `gh pr view <n> -R <repo> --web`。

再補兩個 search 集合——**自己對自己做的動作不會產生通知**（見 watch 裡的說明），
自己指派的、另一個 session 用同一個帳號 request review 的，上面那條查不到：

```bash
gh api -X GET search/issues -f q="is:open assignee:@me" -f per_page=100 \
  --jq '.items[]|"- [assigned] \(.repository_url|sub(".*/repos/";""))#\(.number) — \(.title)\n  \(.html_url)"'
gh api -X GET search/issues -f q="is:open is:pr review-requested:@me" -f per_page=100 \
  --jq '.items[]|"- [review requested] \(.repository_url|sub(".*/repos/";""))#\(.number) — \(.title)\n  \(.html_url)"'
```

兩邊會重疊（別人指派的兩邊都有），合併成一份清單再回答。這兩個集合是「現況」，
不是「新動靜」：待 review 放了一週的也會在裡面，回答時照實說是既有的。

清單空的就直接說沒有，不要編。

**這裡收 `author`，`watch` 不收。** watch 是推播、重精確（不吵人）；
這裡是使用者主動問、重召回（不漏）。兩條路不對稱是設計，不是遺漏——
自己 PR 的動靜不值得打斷人，但主動問的時候該看得到。

## `watch`：在這個 session 掛上即時輪詢

只影響當下這個 session。關掉視窗、session 結束，輪詢就跟著沒了——
下次要監看再打一次 `/doorbell watch`。

### 先檢查有沒有別的在跑

arm 之前先探一次，這樣能直接告訴使用者狀況，而不是掛一個馬上自己退出的 Monitor：

```bash
LOCK="${XDG_STATE_HOME:-$HOME/.local/state}/doorbell/poller.lock"
mkdir -p "${LOCK%/*}"
if ( exec 9>"$LOCK"; flock -n 9 ); then
  echo "沒有其他 doorbell 在跑，可以 arm"
else
  echo "已有 doorbell 在別的 session 跑"
fi
```

**已經有的話就不要 arm**，把狀況講給使用者聽，並告訴他接管的方式（見下方 singleton）。

### 間隔固定 60 秒，不要做成可調

2026-09-01 實測 `/notifications` 回應標頭：`Cache-Control: private, max-age=60`
（資料宣告 60 秒內 fresh）、`X-Poll-Interval: 60`。調更短只會拿到同一份快取、延遲不變。
使用者要求調快就把這段講給他聽。

`gh api` 自己不送 conditional request，所以迴圈手動帶 `If-None-Match`（上一輪的 ETag）。
2026-12-09 實測：回 304 不扣 core 額度（連打 10 次 used 不動），`since` 每輪不同也照樣
304，沒有新通知的時段一小時從 60 次降到 0。`If-Modified-Since` 無效，GitHub 照樣回 200。

### arm

```
Monitor({
  command: '<下面那段>',
  description: 'doorbell：有人在等你',
  persistent: true
})
```

```bash
LOCK="${XDG_STATE_HOME:-$HOME/.local/state}/doorbell/poller.lock"
mkdir -p "${LOCK%/*}"
exec 9>"$LOCK"

# singleton：拿不到鎖就直接退出，不排隊。
# 用 -n 而不是阻塞版是刻意的——阻塞會讓多餘的 poller 埋伏著，前一個死掉就
# 無聲接管，使用者無從知道現在是哪個 session 在收通知。
flock -n 9 || {
  echo "🔔 doorbell 已在另一個 session 執行，這裡不啟動。"
  echo "   要把它接管過來：fuser -k \"$LOCK\" 之後在這裡重打 /doorbell watch"
  exit 0
}

export PATH="$HOME/.local/bin:$HOME/bin:/opt/homebrew/bin:$PATH"
export GH_PROMPT_DISABLED=1 GH_NO_UPDATE_NOTIFIER=1
# watch 不收 author。自己開的 PR 每推一個 commit、CI 每留一次言都會觸發，
# 而那幾乎都是自己已經知道的事——2026-09-03 實測一個下午累積 15 則，全部是噪音。
# 想看自己 PR 的動靜就打 `/doorbell`，上面那條查詢仍然收 author。
REASONS='["review_requested","assign","mention","team_mention"]'

# 下一輪的 since 用「回應的 Date 標頭」而不是本地 date。用本地時鐘有兩個漏洞：
#   1. 空窗：API 回應產生後、本地取時間前落地的通知，下一輪的 since 會跳過它
#   2. 時鐘偏移：本機比 GitHub 快的話，快多少就漏多少
# 退 1 秒是因為 since 是嚴格大於；代價是邊界上偶爾重複一則，比漏掉好。
since=$(date -u -d '1 minute ago' +%Y-%m-%dT%H:%M:%SZ)
etag=   # 上一次 200 回應的 ETag，見上方「間隔固定 60 秒」

# thread id -> 上次通知時該 thread 的 latest_comment_url。只存在記憶體裡：
# 重開 watch 就重來，最多在第一輪重複一則，比落地檔案要處理清理與並發划算。
declare -A seen

# ── 通知 API 的盲點：自己對自己做的動作 ─────────────────────────────
# GitHub 不為「自己觸發的事件」發通知。用自己的帳號指派自己、或另一個 session
# 拿同一個 gh 帳號 request review，/notifications 裡根本沒有這一筆——
# 2026-09-11 有兩支 PR 就是 `assigned actor=Unayung target=Unayung`，
# 通知一筆都沒有，doorbell 自然沉默。所以另外用 search 看「現在指派給我」與
# 「現在等我 review」這兩個集合，有新成員進來才響；第一輪只記錄現況不響，
# 否則一 arm 就把所有既有的待 review 倒出來。
#
# 別人觸發的指派兩條路都看得到，不去重就每次響兩聲。search 那條因此晚兩輪才響，
# 期間（往前推 NOTIFIED_WINDOW 輪內）通知那條已經為同一件事響過就不響。
# 往前推是因為 search 索引有時比通知慢，通知可能先到。同一件事的鍵是
# 「種類 + owner/repo#編號」，種類只有 assign／review，mention 不算同一件事。
# 代價：自己指派的那種延遲約 2 分鐘。
NOTIFIED_WINDOW=5
declare -A notified   # 鍵 -> 通知那條最後一次為它響的輪次
declare -A pending    # 鍵 -> search 第一次看到它的輪次（還沒決定要不要響）
declare -A members    # 鍵 -> 標題；search 集合目前的成員
declare -A primed     # 種類 -> 1：這個種類已經成功查過至少一次
round=0

search_members() {  # $1=種類 $2=查詢
  local kind=$1 q=$2 out rc flag key title mk err
  local -A cur=()
  # stderr 要分開接，不能 2>&1：環境裡任何工具往 stderr 寫一行（2026-09-12 實測 mise 的
  # `WARN missing: claude@2.1.269`）都會變成 out 的第一行，flag 就不是 true/false，
  # 每一輪都被判成失敗跳過——而那個樣子跟「API 真的壞了」一模一樣。失敗時仍然要把
  # stderr 印出來（不印等於自己蒙眼），只是不讓它污染解析。
  err=$(mktemp)
  out=$(timeout 30 gh api -X GET search/issues -f q="$q" -f per_page=100 \
        --jq '.incomplete_results, (.items[]|[((.repository_url|sub(".*/repos/";""))+"#"+(.number|tostring)), .title]|@tsv)' 2>"$err")
  rc=$?
  flag=${out%%$'\n'*}
  if [ $rc -ne 0 ] || { [ "$flag" != true ] && [ "$flag" != false ]; }; then
    # 失敗就整輪跳過、集合不動，下一輪再比；不然會把「查不到」當成「全部移出」，
    # 等查得到時又當成全部新進來，一次響一整排。
    echo "⚠️ doorbell: search（$kind）失敗（exit=$rc），這輪跳過"
    { printf '%s' "$out" | head -c 200; printf ' ‖ stderr: '; head -c 200 "$err"; } | tr '\n' ' ' | sed 's/^/   └ /'; echo
    rm -f "$err"
    return
  fi
  rm -f "$err"
  [ "$flag" = true ] && echo "⚠️ doorbell: search（$kind）回報 incomplete_results，這輪結果可能不完整"
  while IFS=$'\t' read -r key title; do
    [ -n "$key" ] && cur["$key"]=$title
  done < <(printf '%s\n' "$out" | tail -n +2)
  for key in "${!cur[@]}"; do
    mk="$kind $key"
    if [ -z "${members[$mk]+x}" ] && [ -n "${primed[$kind]}" ]; then
      pending[$mk]=$round
    fi
    members[$mk]=${cur[$key]}
  done
  # 移出集合的要清掉，之後再進來（例如作者 re-request review）才會再響
  for mk in "${!members[@]}"; do
    [[ $mk == "$kind "* ]] || continue
    if [ -z "${cur[${mk#* }]+x}" ]; then unset 'members[$mk]' 'pending[$mk]'; fi
  done
  primed[$kind]=1
}

fire_pending() {
  local pk p n kind label
  for pk in "${!pending[@]}"; do
    # 先取到變數再算：鍵裡有 `#`，直接放進 (( )) 會被當成「進位#數字」語法
    p=${pending[$pk]}
    (( round - p >= 2 )) || continue
    n=${notified[$pk]:-}
    if [ -z "$n" ] || (( n < p - NOTIFIED_WINDOW )); then
      kind=${pk%% *}
      [ "$kind" = assign ] && label=assign || label=review_requested
      echo "🔔 [$label·search] ${pk#* } — ${members[$pk]}"
    fi
    unset 'pending[$pk]'
  done
}

while true; do
  round=$((round + 1))
  resp=$(mktemp)
  hdr=(); [ -n "$etag" ] && hdr=(-H "If-None-Match: $etag")
  timeout 30 gh api -i "${hdr[@]}" "/notifications?since=$since&all=false&per_page=50" > "$resp" 2>&1
  rc=$?
  st=$(sed -n 's/^HTTP\/[0-9.]* \([0-9][0-9]*\).*/\1/p' "$resp" | head -1)
  if [ "$st" = 304 ]; then
    # 沒有新通知，since 與 etag 都不動。gh 對 304 回 exit 1（stderr 印 `gh: HTTP 304`），
    # 要在失敗分支之前攔下來，不然每分鐘印一次假警告。
    :
  elif [ $rc -eq 0 ]; then
    etag=$(sed -n 's/^[Ee][Tt]ag: *//p' "$resp" | head -1 | tr -d '\r')
    # ⚠️ 不要加「跳過 bot 帳號」那一層。codex-review / post-review 都是
    # github-actions[bot]，而它們貼的是 P1 findings —— 2026-09-02 差點把兩個
    # P1（清空工具綁定、缺 confirm 的破壞性頻道解綁）濾掉。降噪要看內容不看來源。
    #
    # 去重的鍵是 thread id + latest_comment_url，不是 reason。GitHub 對同一個
    # thread 的每次 push / CI 狀態變化都會更新通知，而 latest_comment_url 只有
    # 真的有人留言才會變 —— 一支一天推 25 個 commit 的 PR（2026-09-03 實測）
    # 用 reason 過濾擋不住，用這個鍵一次也不會多響。
    # ⚠️ 這裡一定要用 process substitution（`done < <(...)`）而不是
    # `... | while`：管線會把 while 丟進 subshell，seen 每輪重置成空，
    # 去重靜默失效——而失效的樣子跟「本來就有新留言」一模一樣，不會有人發現。
    #
    # 看過的 thread 只有在 latest_comment_url 變成「真的留言」時才響。它也會變成
    # null 或等於 subject.url——那代表最後一個動作不是留言（merge、刪分支、同步分支）。
    # 2026-09-11 同樣那兩支 PR 合併後二十分鐘各變成 null 一次，沒人留言卻各響一聲。
    # 第一次看到的 thread 不受這條限制：新的 review 請求本來就沒有留言。
    while IFS=$'\t' read -r tid lcu surl nk line; do
      [ -z "$tid" ] && continue
      [ "${seen[$tid]-}" = "$lcu" ] && continue
      first=${seen[$tid]+no}
      seen[$tid]="$lcu"
      if [ -z "$first" ] || { [ "$lcu" != "-" ] && [ "$lcu" != "$surl" ]; }; then
        echo "$line"
        # 記下響過的指派／review 請求，search 那條就不會為同一件事再響
        [ "$nk" != "-" ] && notified[$nk]=$round
      fi
    done < <(awk 'f{print} /^\r?$/{f=1}' "$resp" \
      | jq -r ".[]|select(.reason|IN(${REASONS}[]))
               |((.subject.url // \"\"
                  | capture(\"repos/(?<r>[^/]+/[^/]+)/(pulls|issues)/(?<n>[0-9]+)\")) // null) as \$m
               |(if \$m != null and (.reason == \"assign\" or .reason == \"review_requested\")
                 then (if .reason == \"assign\" then \"assign\" else \"review\" end) + \" \" + \$m.r + \"#\" + \$m.n
                 else \"-\" end) as \$nk
               |[.id, (.subject.latest_comment_url // \"-\"), (.subject.url // \"-\"), \$nk,
                 \"🔔 [\(.reason)] \(.repository.full_name) — \(.subject.title)\"]
               |@tsv")
    # 只有成功才推進 since。失敗就保留原值，下一輪重查同一個區間，不會漏。
    # 用 sed 不用 grep：某些環境的 grep 對 -im1 這種合併短選項會炸
    # （實測 "unknown option '-G'"），而且是靜默的——d 變空、since 永遠不前進。
    d=$(sed -n 's/^[Dd]ate: *//p' "$resp" | head -1 | tr -d '\r')
    if [ -n "$d" ]; then
      since=$(date -u -d "$d - 1 second" +%Y-%m-%dT%H:%M:%SZ)
    else
      # 抽不到就要吵。靜默不前進 = 每輪重掃同一區間，看起來一切正常但其實壞了。
      echo "⚠️ doorbell: 取不到回應的 Date 標頭，since 未前進（仍為 $since）"
    fi
  else
    # 一定要把實際錯誤帶出來。只印「失敗了」等於逼下一個人從外面猜，而外面
    # 什麼都重現不出來——2026-09-02 為此連查了六輪環境、額度、fd、mktemp 全是好的。
    echo "⚠️ doorbell: gh notifications 失敗（exit=$rc），保留 since=$since 下輪重查"
    head -c 400 "$resp" 2>/dev/null | tr '\n' ' ' | sed 's/^/   └ /'
    echo
  fi
  rm -f "$resp"
  # search 有自己的額度（每分鐘 30 次），每輪兩次不影響 /notifications 那份
  search_members assign "is:open assignee:@me"
  search_members review "is:open is:pr review-requested:@me"
  fire_pending
  sleep 60
done
```

## singleton：全機只准一個

鎖是 `${XDG_STATE_HOME:-$HOME/.local/state}/doorbell/poller.lock`，綁在 fd 上，
所以 process 被 `kill -9`、當機、斷電都會自動釋放，不會留 stale lock。

- 第二個 session 打 `/doorbell watch` → **拒絕啟動並說明**，不排隊、不埋伏
- 想換到別的 session 收通知 → 明確接管，兩步：

```bash
fuser -k "${XDG_STATE_HOME:-$HOME/.local/state}/doorbell/poller.lock"
# 然後在想要的 session 打 /doorbell watch
```

沒有 hook、沒有旗標檔，所以開再多 session 都不會有 doorbell 自己冒出來。

## `unwatch` / `stop`：關掉

用 TaskStop 停掉這個 session 的 doorbell Monitor。沒有別的狀態要清。

不在這個 session 的話用 `fuser -k` 那行。

## 處理完要標已讀

訊號要從清單消失才不會一直重複出現：

```bash
gh api -X PATCH /notifications/threads/<thread_id>
```

`thread_id` 從上面查詢加 `.id` 取得。**不要**用 `PUT /notifications` 全標已讀——
那會把還沒處理的一起蓋掉。

## 大量分流／清理：先算次數，狀態用 GraphQL 一批查

未讀積了幾百、上千則要分流時，**不要逐則打 REST**。2026-12-09 一個 session 寫了逐則
檢查的腳本，每則重抓 thread、`gh pr view`、查 reviews 各一次，1500 則約 4500 次，
把一小時的 core 額度（5000，gh、Hermes、所有 session 共用）用光，連 `hermes update` 都被擋。

- 列表本身已經有 `reason`、`subject.type`、`subject.url`，不用再 GET 每個 thread。
  列表本身也要錢：notifications 每頁上限 50，reason 是抓下來才過濾，所以是「未讀總數÷50」次
  （12-09 實測約 45 次）
- PR／issue 狀態用 GraphQL alias 一批查：實測 38 則一個查詢、cost 1，扣的是 GraphQL 另一份額度
- 標已讀的 PATCH 一則一次，省不掉。動手前先算總次數、看 `gh api rate_limit`，
  超過約 500 次先跟使用者講

```bash
cd "$(mktemp -d)"
gh api "/notifications?all=false&per_page=50" --paginate --jq \
  '.[]|select(.reason|IN("review_requested","assign","mention","team_mention"))
    |select(.subject.url // ""|test("/(pulls|issues)/[0-9]+$"))
    |"\(.id) \(.subject.url|sub(".*/repos/";""))"' > threads.txt
me=$(gh api graphql -f query='{viewer{login}}' --jq .data.viewer.login)
split -l 50 threads.txt batch.
for f in batch.*; do
  q=$(jq -Rrn --arg me "$me" '[inputs|split(" ")|{id:.[0], p:(.[1]|split("/"))}]
    | "query{" + (map("t\(.id):repository(owner:\"\(.p[0])\",name:\"\(.p[1])\"){issueOrPullRequest(number:\(.p[3])){... on PullRequest{state headRefOid reviews(author:\"\($me)\",last:1){nodes{commit{oid}}}} ... on Issue{state}}}") | join(" ")) + "}"' < "$f")
  # 用 | jq 不用 --jq：批次裡只要一筆查不到（repo 刪了、沒權限），gh 回 exit 1 並忽略 --jq，
  # 改吐原始 JSON。其他筆的資料仍在，不能整批丟掉；查不到的那則不輸出，維持未讀。
  gh api graphql -f query="$q" | jq -r '.data|to_entries[]|select(.value.issueOrPullRequest)
    |.value.issueOrPullRequest as $x
    |"\(.key[1:]) \($x.state) \(if $x.headRefOid == null then "-"
        elif $x.reviews.nodes[0] == null then "no-review"
        elif $x.reviews.nodes[0].commit.oid == $x.headRefOid then "same-head"
        else "head-moved" end)"'
done
```

輸出每行 `<thread_id> <OPEN|MERGED|CLOSED> <same-head|head-moved|no-review|->`，
MERGED／CLOSED 的通常可以直接標已讀。

## 認領任務

```bash
gh issue edit <n> -R <repo> --add-assignee <me> && \
gh issue view <n> -R <repo> --json assignees --jq '.assignees[].login'
```

第二段是 read-back。GitHub 允許多 assignee，兩個人同時認領會兩個都在，
回讀發現不只自己就要按事先講好的規則退讓。
