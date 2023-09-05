## CORS
- tester les CORS du backend avec ce site : https://cors-test.codehappy.dev/

## Validation et sanitization

**To validate** is to make sure that the input matches your business rules. If it doesn't, you reject the input. You could be expecting user to provide you a number but if you receive something that's not a number, then that's a validation error.

Whereas **sanitizing** means to ensure that the format of the input doesn't break its container. This could be a semicolon(;) mistakenly added to the input by the user so you remove/escape it for him when it gets sent to you. Sanitization is also used to escape any attempt to cause data corruption when dealing with database based on user input.


### NestJs validation
- La notion de pipes : https://docs.nestjs.com/pipes
- Validation with class-validator : https://docs.nestjs.com/techniques/validation
- validation des données pour les websockets : https://stackoverflow.com/questions/60749135/nestjs-validationpipe-in-websocketgateway-returns-internal-server-error and https://stackoverflow.com/questions/75043185/how-to-catch-validation-error-message-nestjs-gateway-socket-io
### Sanitization
- https://stackoverflow.com/questions/64313399/how-to-properly-sanitize-nestjs-input

### Prisma sanitization
Prisma se charge de sanitization des données to prevent SQL injections : https://www.prisma.io/docs/concepts/components/prisma-client/raw-database-access#sql-injection
## Websockets
- validation et authorization : https://www.delightfulengineering.com/blog/nest-websockets/pipes-and-validation