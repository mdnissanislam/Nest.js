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
auth.controller.ts
admin.controller.ts

## 3. Decorator 
```
@Controller()
@Get()
@Injectable()
```
Express.js
```
route.get('/users', getUsers)
route.post('/users', createUsers)
route.delete('/users', deleteUsers)

app.use('/users', userRoutes)
```
## Start project
Open terminal and run this command
```
npm i -g @nestjs/cli
nest new my-project
```