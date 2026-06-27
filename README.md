## NextJS API---> Proxy

### proxy.ts [if you access any path then execute proxy.ts file]
![](https://imgur.com/4neGKfg.png)

```bash
import { NextRequest, NextResponse } from "next/server";


export function proxy(request: NextRequest){
    console.log("proxy is new name of middleware")
}
```
---
