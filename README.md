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
