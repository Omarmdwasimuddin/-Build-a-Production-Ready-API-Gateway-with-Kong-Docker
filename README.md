# Kong ও Docker দিয়ে API Gateway (NestJS + Nx)

এই গাইডে আমরা একটি NestJS service-এর **দুটি instance** চালাবো, আর সামনে **Kong API Gateway** বসিয়ে request দুটির মধ্যে ভাগ করে দেবো (load balancing)।

---

## ১. পুরো ব্যাপারটা এক নজরে

```text
                                        ┌──> user-service (port 3000)
Client ──> Kong Gateway (port 8000) ────┤
                                        └──> user-service (port 3001)
```

| শব্দ | সহজ অর্থ |
|---|---|
| **API Gateway** | সব request-এর প্রবেশদ্বার। Client শুধু gateway-কে চেনে |
| **Upstream** | একই service-এর কয়েকটি instance-এর একটি দল |
| **Target** | দলের প্রতিটি instance (host + port) |
| **Service** | Kong যে backend-এ request পাঠাবে |
| **Route** | কোন path-এ request এলে কোন service-এ যাবে |
| **DB-less mode** | Database ছাড়া, শুধু একটি YAML file দিয়ে Kong চালানো |

**যা লাগবে:** Node.js, Docker, আর Windows হলে WSL (Ubuntu)।

---

## ২. Nx Workspace তৈরি

```bash
npx create-nx-workspace@latest nest-kong-course
cd nest-kong-course
```

NestJS plugin install করে app বানাই:

```bash
npm i -D @nx/nest
npx nx g @nx/nest:app user-service
```

---

## ৩. Controller লেখা

**File:** `user-service/src/app/app.controller.ts`

```ts
import { Controller, Get } from '@nestjs/common';

@Controller('users')
export class AppController {
  @Get()
  getUsers() {
    return {
      success: true,
      message: 'Users fetched successfully!',
      servedByPort: process.env.PORT || 3000,
    };
  }
}
```

`servedByPort` দেখে আমরা বুঝবো **কোন instance** response দিয়েছে। Load balancing পরীক্ষা করার জন্যই এটি রাখা।

> Generator যদি `app.controller.spec.ts` বা `getData()` ব্যবহার করা test বানিয়ে থাকে, সেটি এই পরিবর্তনের পর fail করবে। Test-টিও update করে নিতে হবে।

---

## ৪. `main.ts`

**File:** `user-service/src/main.ts`

```ts
import { Logger } from '@nestjs/common';
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app/app.module';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  const globalPrefix = 'api';
  app.setGlobalPrefix(globalPrefix);
  const port = process.env.PORT || 3000;
  await app.listen(port, '0.0.0.0');
  Logger.log(
    `🚀 Application is running on: http://localhost:${port}/${globalPrefix}`,
  );
}

bootstrap();
```

| Line | কাজ |
|---|---|
| `setGlobalPrefix('api')` | সব route-এর আগে `/api` যোগ হয়, তাই URL হয় `/api/users` |
| `process.env.PORT \|\| 3000` | `PORT` দিলে সেটি, না দিলে 3000 |
| `'0.0.0.0'` | শুধু localhost না, বাইরে থেকেও (যেমন Docker container) connect করা যায় |

---

## ৫. Kong Configuration

Project-এর root folder-এ `kong/kong.yml` বানাও:

```yaml
_format_version: "3.0"

upstreams:
  - name: user-service-upstream
    targets:
      - target: host.docker.internal:3000
        weight: 100
      - target: host.docker.internal:3001
        weight: 100

services:
  - name: user-service
    url: http://user-service-upstream

    routes:
      - name: users-route
        paths:
          - /api/users
        strip_path: false
```

| অংশ | কাজ |
|---|---|
| `targets` | দুটি instance-এর ঠিকানা |
| `weight: 100` | দুটির weight সমান, তাই request সমানভাবে ভাগ হয় |
| `url: http://user-service-upstream` | এখানে host হিসেবে upstream-এর **নাম** দেওয়া হয়েছে |
| `host.docker.internal` | Container থেকে host machine-কে বোঝায় |
| `strip_path: false` | `/api/users` path-টি কেটে না ফেলে backend-এ পাঠায় |

---

## ৬. Docker Compose

Root folder-এ `docker-compose.yml` বানাও:

```yaml
services:
  kong:
    image: kong:3.8
    container_name: kong
    restart: unless-stopped
    environment:
      KONG_DATABASE: "off"
      KONG_DECLARATIVE_CONFIG: /kong/declarative/kong.yml
      KONG_PROXY_ACCESS_LOG: /dev/stdout
      KONG_ADMIN_ACCESS_LOG: /dev/stdout
      KONG_PROXY_ERROR_LOG: /dev/stderr
      KONG_ADMIN_ERROR_LOG: /dev/stderr
      KONG_ADMIN_LISTEN: 0.0.0.0:8001
    ports:
      - "8000:8000"             # Proxy (client এখানে request পাঠায়)
      - "127.0.0.1:8001:8001"   # Admin API (শুধু নিজের machine থেকে)
    volumes:
      - ./kong/kong.yml:/kong/declarative/kong.yml:ro
    extra_hosts:
      - "host.docker.internal:host-gateway"
```

> ⚠️ **Admin API (8001) কখনো public করবে না।** এটি দিয়ে Kong-এর configuration দেখা ও নিয়ন্ত্রণ করা যায়।

---

## ৭. Run করা

Windows হলে আগে WSL-এ ঢোকো:

```bash
wsl -d Ubuntu
```

তারপর project folder-এ যাও।

### Terminal ১: প্রথম instance (port 3000)

```bash
npx nx serve user-service
```

### Terminal ২: দ্বিতীয় instance (port 3001)

```bash
npx nx build user-service
PORT=3001 node user-service/dist/main.js
```

> Nx version ভেদে output folder `dist/user-service/main.js`-ও হতে পারে। Build শেষে কোথায় file তৈরি হলো দেখে নাও।

### Terminal ৩: Kong চালু

```bash
docker compose up -d
docker ps
```

---

## ৮. Test করা

নিচের command কয়েকবার চালাও:

```bash
curl http://localhost:8000/api/users
```

**প্রত্যাশিত response:**

```json
{"success":true,"message":"Users fetched successfully!","servedByPort":"3001"}
```

`servedByPort` কখনো `3000`, কখনো `3001` এলে **load balancing কাজ করছে**। ✅

### Output screenshot

<img width="429" height="514" alt="Kong load balancing output" src="https://github.com/user-attachments/assets/727264e8-25fb-4367-b3c5-8aa7a426649f" />

<img width="422" height="329" alt="image" src="https://github.com/user-attachments/assets/6d9e9290-36ab-4a30-a30c-9bfc7a0027c4" />

---

## ৯. সমস্যা হলে

| সমস্যা | কী দেখবে |
|---|---|
| `no Route matched` | URL ঠিক `/api/users` কিনা |
| `502 Bad Gateway` | দুটি instance চালু আছে কিনা। Docker Desktop ব্যবহার করলে `host.docker.internal` ঠিকভাবে WSL-এ পৌঁছাচ্ছে কিনা |
| Kong বারবার restart হচ্ছে | `docker logs kong` দেখো (সাধারণত YAML-এর indentation ভুল) |
| `kong.yml` বদলালেও কাজ হচ্ছে না | `docker compose restart kong` চালাও |

সব বন্ধ করতে: `docker compose down`, আর Nest-এর terminal-গুলোতে `Ctrl + C`।

---

## ১০. Production-এর আগে যা বাকি

এই setup শেখার জন্য ভালো ভিত্তি, তবে **পুরোপুরি production ready নয়**। আরও দরকার:

- **Health check:** বন্ধ instance-এ request যাওয়া আটকাতে
- **Rate limiting:** `rate-limiting` plugin
- **Authentication:** `jwt` বা `key-auth` plugin
- **HTTPS/TLS:** নিরাপদ connection
- **NestJS-ও container-এ চালানো:** `host.docker.internal`-এর বদলে Docker network-এর service name ব্যবহার
- **Logging ও monitoring:** যেমন `prometheus` plugin

---

## সংক্ষেপে

1. Nx দিয়ে NestJS service বানালাম
2. একই service দুটি port-এ চালালাম
3. `kong.yml`-এ upstream, service ও route লিখলাম
4. Docker Compose দিয়ে Kong চালালাম
5. `:8000`-এ request পাঠিয়ে load balancing যাচাই করলাম
