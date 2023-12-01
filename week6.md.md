# AI/模板/session
## fetchHtml.js
```
const textResponse = await fetch("https://example.com/");   (呼叫fetch網頁)
const textData = await textResponse.text();
console.log(textData);


deno run -A fetchHtml > example.com.html   (>)是轉向

```