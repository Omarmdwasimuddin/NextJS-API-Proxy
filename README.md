## NextJS API---> Proxy

### proxy.ts [if you access any path then execute proxy.ts file]
![](https://imgur.com/4neGKfg.png)

```bash
import { NextRequest } from "next/server";
import { NextResponse } from "next/server";


export function proxy(request: Request){
    console.log("proxy is new name of middleware")
}
```
---
