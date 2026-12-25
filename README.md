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
```bash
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
```bash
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
