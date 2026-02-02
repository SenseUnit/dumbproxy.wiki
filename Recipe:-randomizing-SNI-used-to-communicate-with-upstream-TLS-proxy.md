Dumbproxy also supports dynamic SNI spoofing. You can take some SNI whitelist (like [this one](https://github.com/hxehex/russia-mobile-internet-whitelist/blob/main/whitelist.txt) and specify the following script in `-js-proxy-router`:

```js
const sniList = readFile("whitelist.txt")
  .split(/\r?\n|\r|\n/g)
  .map(line => line.replace(/#.*$/, "").trim())
  .filter(line => line !== "");

const pick = arr => arr[Math.floor(Math.random() * arr.length)];

//print("loaded domains:");
//print(JSON.stringify(Array.from(sniList)));

function getProxy(req, dst, username) {
  const sni = pick(sniList);
  const proxyURL = `https://USERNAME:PASSWORD@203.0.113.99:443?sni=${sni}`;
  print(`proxyURL = ${proxyURL}`);
  return proxyURL;
}
```