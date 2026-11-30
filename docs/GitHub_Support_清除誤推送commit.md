# 清除誤推送 commit（GitHub Support）

> **狀態：已完成（2026-11-30）**<br>
> GitHub Support 已確認 `takan003/campus-toolkit` 的
> `a528bff07891b86a94982f935e466c89f31c4aef` 無法再透過網頁或 API 以 SHA 開啟
> （ticket **#4986249**）。<br>
> 注意：不要從任何含舊歷史的本機副本把該 commit 再 push 回 GitHub。

## 結果

1. GitHub Support 已完成 `takan003/campus-toolkit` 的清理。
1. 受影響 commit `a528bff07891b86a94982f935e466c89f31c4aef` 已無法以 SHA 開啟。
1. `group01-hlgs/campus-toolkit` 已設為 private 或刪除，公開網址也回 404。
1. 本機沒有 branch／tag 指向該 commit；請勿從其他舊副本 push 舊歷史。

---

以下保留當時的處理紀錄，供未來遇到類似情況參考。

## 處理步驟

1. GitHub → repo → **Settings → General → Danger Zone → Change repository visibility → Private**（暫時）。
1. **先用 `takan003` 帳號登入 GitHub**，再開官方文件頁：

   <https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository>

   拉到頁面最下方，點 **Contact support**。這會帶你到正確的支援表單；直接開 <https://support.github.com/request> 也可以，但一定要先登入，否則只會看到 Loading。
1. 表單若要求選類別，選最接近的 **Repository** 或 **Account → Security**；沒有完全符合的就選 **Other**。
1. 在訊息第一行先寫：

   ```text
   This is a sensitive-data removal request per the GitHub Docs page, not a technical support question.
   ```

   這樣比較不會被當成一般技術問題回覆。免費帳號若顯示「technical support not included」，仍可送敏感資料移除請求。
1. 貼上下方英文說明，送出。
1. 等 GitHub 回覆後，用這個網址確認是否已回 **404**：

   ```text
   https://api.github.com/repos/takan003/campus-toolkit/commits/a528bff07891b86a94982f935e466c89f31c4aef
   ```

1. 確認 fork `61018702/campus-toolkit` 沒有該 commit（目前查詢為 404）。
1. 確認清除後，再把 repo 改回 public。

## 送出時要附的資訊

| 項目 | 內容 |
|---|---|
| Owner／repo | `takan003/campus-toolkit` |
| Commit SHA | `a528bff07891b86a94982f935e466c89f31c4aef` |
| 受影響 PR 數量 | `0`（目前沒有 PR 參照這個 commit） |
| 已知 fork | `61018702/campus-toolkit` 查詢為 404，沒有這個 commit |
| LFS | 無 |
| 處理方式 | 已 force-push，該 commit 不在任何分支或標籤上 |

## 英文申請範本

```text
Hello GitHub Support,

This is a sensitive-data removal request per the GitHub Docs page, not a technical support question.

I accidentally pushed a commit containing sensitive security research data to a public repository, then force-pushed to remove it. The commit is no longer reachable from any branch or tag, but it is still accessible by SHA through the GitHub API and web UI.

Repository: takan003/campus-toolkit
Commit SHA: a528bff07891b86a94982f935e466c89f31c4aef
Default branch: main
Current visibility: public

Affected pull requests: 0
Known fork: 61018702/campus-toolkit (returns 404 for this SHA)
LFS objects: none
History rewrite: I force-pushed the branch; the commit is not on any branch or tag.

The commit contains a security diagnosis document with a proof-of-concept payload. Please purge this commit and any cached or unreachable objects associated with it so it cannot be accessed by SHA. The content has already been removed from the current tree.

Please let me know if you need any additional information.

Thank you.
```

## 注意事項

1. 申請內容不要貼上攻擊 payload 或完整診斷文件，只提供 commit SHA 與用途說明即可。
1. 如果 GitHub 要求確認 commit 已不可達，可回覆：`git rev-list --all` 已不含該 SHA，且目前分支／標籤都沒有指向它。
1. 清除完成前，不要再把 repo 改回 public。
1. 若 fork 之後也出現同一個 SHA，對該 fork 重複同樣的 Support 流程。
