# Nest.js

## 1. TypeScript

## 2. Dependency Injection

users.controller.ts

```
const prisma = new PrismaClient()
const userService = new UserService(prisma)

constructor (
    private userService: UserService,
){}

```
auth.controller.ts <br>
admin.controller.ts

## 3. Decorator 

```
@Controller()
@Get()
@Injectable()
```
## Express.js

```
route.get('/users', getUsers)
route.post('/users', createUsers)
route.delete('/users', deleteUsers)

app.use('/users', userRoutes)
```

## 4. Type

```
app.controller.ts
app.module.ts
app.service.ts
```

## 5. Module

### 5.1 Service (Business logic)
src/user/user.service.ts
```
nest g service user
```
### 5.2 Controller (Handles requests)
src/user/user.controller.ts
```
nest g controller user
```

### 5.3 Module (Wires together)
src/user/user.module.ts
```
nest g module user
```

### 5.4 app.module.ts

```
import { Module } from '@nestjs/common';
import { AppController } from '@./app.controller';
import { AppService } from '@./app.service';
import { UserModule } from '@./user/user.module';

@Module({
    imports: [UserModule],
    controller: [AppController],
    providers: [AppService],
})

export class AppModule {}
```

### 5.5 user.module.ts

```
import { Module } from '@nestjs/common';
import { UserController } from '@./user.controller';
import { UserService } from '@./user.service';

@Module({
    controller: [UserController],
    providers: [UserService],
})

export class UserModule {}

```
### 5.6 user.controller.ts

```
import { Controller } from '@nestjs/common';

@Controller('user')
Note: user is route ./user

export class UserController {}
```

### Request -> Controller -> Service -> DataBase
### Response <- Controller <-(Result)<- Service <- DataBase
```
Controller handle Http

Service handle Logic
```

## 6. Controller
./user/user.controller.ts
```
@Get() - Fetch data.
@Post() - Create a new data
@Put() - Update data
@Patch()
@Delete() - Delete data
@Options()
```

@Get()<br>
Route handler(method) Decorator. Routes Http get requests to the specified path.

### 6.1 Parameter Decorators
```
GET /products/42?sort=price&order=asc
GET URL?Query
```

URL
```
/products/42
```

Query String
```
sort = price
order = asc
```

Request body
```
{
    "name": "Readme pro",
    "price": 23123,
    "category": "Mobile"
}
```

### 6.2 DTO(Data Transfer Object)

```
export class CreateLogIn{
    email: string;
    password: string;
}
```

## Extension
For api;
```
REST Client by Huachao Mao
```

## Start project
Open terminal and run this command
```
npm i -g @nestjs/cli
```
To update run:
```
npm install -g npm@12.2.3
```
Create project:
```
nest new my-project
```
Run project
```
npm run start
```

watch
```
npm run start:dev
```