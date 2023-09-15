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
Prisma se charge de sanitization des données to prevent SQL injections :
- https://www.prisma.io/docs/concepts/components/prisma-client/raw-database-access#sql-injection
- https://www.prisma.io/docs/concepts/overview/prisma-in-your-stack/is-prisma-an-orm#benefits-of-orms
## Websockets
- validation et authorization : https://www.delightfulengineering.com/blog/nest-websockets/pipes-and-validation


## Serialization 
Serialization is a process that happens before objects are returned in a network response. 
Il ne faut jamais envoyer les données sécurisées au front sauf quand c’est nécessaire

Utiliser class-transform avec nestjs pour faire ça via les DTO:

Actually, I think the most efficient way to do it (especially in case you are using this as an API response) is to use [class-transformer](https://github.com/typestack/class-transformer). With it, you can create a DTO class for the user, that doesn't expose, for example, the password field. Then, use the plainToClass function to convert the user entity (that comes from Prisma and includes the password) to the user DTO class (that doesn't include the user's password). That's how you get rid of the password.

- https://docs.nestjs.com/techniques/serialization#exclude-properties
- https://stackoverflow.com/questions/50360101/how-to-exclude-entity-field-from-returned-by-controller-json-nestjs-typeorm

- Voir aussi ce lien pour créer un custom interceptor : https://docs.nestjs.com/interceptors#binding-interceptors