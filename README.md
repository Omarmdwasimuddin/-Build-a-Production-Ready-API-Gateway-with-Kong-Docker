# Build a Production Ready API Gateway with Kong Docker

####
```bash
npx create-nx-workspace@latest nest-kong-course
```
---

####
```bash
npm i -D @nx/nest
```
```bash
nx g @nx/nest:app user-service
```
---

#### `user-service/src/app/app.controller.ts`
```ts
import { Controller, Get } from '@nestjs/common';

@Controller('users')
export class AppController {
  @Get()
  getUsers(){
    return{
      success: true,
      message: "Users fetched successfully!",
      servedByPort: process.env.PORT || 3000
    }
  }
}
```
---


#### `user-service/src/main.ts`
```ts
/**
 * This is not a production server yet!
 * This is only a minimal backend to get started.
 */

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
---


#### root e folder banaw---> `kong/kong.yml`
```ts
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
---

#### file banaw---> `docker-compose.yml`
```ts
version: "3.9"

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

      - "8000:8000"

      - "8001:8001"

    volumes:

      - ./kong/kong.yml:/kong/declarative/kong.yml

    extra_hosts:

      - "host.docker.internal:host-gateway"
```
---


####
```bash
wsl -d Ubuntu
```
```bash
docker compose up -d
```
```bash
docker ps
```
```bash
nx serve user-service
```
<img width="429" height="514" alt="image" src="https://github.com/user-attachments/assets/727264e8-25fb-4367-b3c5-8aa7a426649f" />


---
