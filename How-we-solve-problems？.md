## Short Url

## access token
#323
本來，在網站或app或遊戲的登錄機制SOP設計上，會有登錄和登出。
但 dapp 生態要求自動登錄，但沒有登出，這樣是一種新的流程。
密碼學告訴我們不要設計自己的加密 func。
新的流程，需要縝密地設計，顯然我們沒做過。

在手機錢包登出或是關掉 dapp，並不等於在 dapp 裡登出，因為 dapp 只會在要求簽名的時候才判斷有沒有連著錢包。
那加上了 access token ，在沒有登出階段的情況下，自然不會有登出銷毀 access token 這事

然後有人沒考慮要去取得新 access token for other user.
本來設計是每次都取一次新的，被修，然後就產生了不同人用同一個 access token 的蠢事

後端又沒有寫被拒是 token 過期還是對不上人頭
