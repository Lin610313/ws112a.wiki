# 第 14 週 -- Ｇithub action static + Vercel.app
```
vercel架站
提供即時部署、自動彈性擴展，並且預設導入GIT Project，讓前端團隊可以輕鬆地開發、預覽和部署.
希望可以一鍵部屬，使用Next.js(是一個全端開發環境)

```
## 網站安全
```
cors
CORS (Cross-Origin Resource Sharing) 是針對不同源的請求而定的規範，透過 JavaScript 存取非同源資源時，server 必須明確告知瀏覽器允許何種請求，只有 server 允許的請求能夠被瀏覽器實際發送，否則會失敗。
1. 同源政策
相同的通訊協定 (protocol)，即 http/https
相同的網域 (domain)
相同的通訊埠 (port)
2. 簡單跨來源請求
只能是 HTTP GET, POST or HEAD 方法
3. Origin
瀏覽器發送跨來源請求時，會帶一個 Origin header，表示這個請求的來源

```