# @wrk-t/ts-exc

Type-safe HTTP exception and response DTOs for NestJS.

Every HTTP status code as a typed class with Swagger `@ApiProperty` decorators,
middleware support, and a built-in generator to regenerate DTOs from a status-code map.

## Install

```bash
pnpm add @wrk-t/ts-exc
```

Peer dependencies:

- `@nestjs/common` ≥ 10
- `@nestjs/swagger` ≥ 7

## Usage

```ts
import { OkDto, CreatedDto, NotFoundDto, BadRequestDto } from "@wrk-t/ts-exc";

// In controllers:
@Get(":id")
async findById(@Param("id") id: string) {
  const result = await this.service.findById(id);
  if (!result) throw new NotFoundDto();
  return new OkDto(result);
}

@Post()
async create(@Body() data: CreateDto) {
  const result = await this.service.create(data);
  return new CreatedDto(result);
}
```

## Included DTOs

### Success (plain classes)

`OkDto`, `CreatedDto`, `AcceptedDto`, `NoContentDto`, `FoundDto`, `NotModifiedDto`, `ContinueDto`, `SwitchingProtocolsDto`, `ProcessingDto`, `EarlyhintsDto`, `NonAuthoritativeInformationDto`, `ResetContentDto`, `PartialContentDto`, `MultiStatusDto`, `AlreadyReportedDto`, `MovedPermanentlyDto`, `SeeOtherDto`, `TemporaryRedirectDto`, `PermanentRedirectDto`

### Errors (extend HttpException)

`BadRequestDto`, `UnauthorizedDto`, `ForbiddenDto`, `NotFoundDto`, `ConflictDto`, `InternalServerErrorDto`, `NotImplementedDto`, `BadGatewayDto`, `ServiceUnavailableDto`, `GatewayTimeoutDto`, `TooManyRequestsDto`, `UnprocessableEntityDto`, `MethodNotAllowedDto`, `NotAcceptableDto`, `RequestTimeoutDto`, `PayloadTooLargeDto`, `UnsupportedMediaTypeDto`, `GoneDto`, `PreconditionFailedDto`, `MisdirectedDto`, `LockedDto`, `FailedDependencyDto`, `PreconditionRequiredDto`, `RequestedRangeNotSatisfiableDto`, `ExpectationFailedDto`, `IAmATeapotDto`, `HttpVersionNotSupportedDto`, `InsufficientStorageDto`, `LoopDetectedDto`, `PaymentRequiredDto`, `ProxyAuthenticationRequiredDto`, `LengthRequiredDto`, `UriTooLongDto`

### Base classes

`HttpException`, `Exception`, `BaseException`, `ValidationErrorDto`

## Error details

Every error DTO extends `Exception` and carries two separate bags of context:

- `details(info)` — **server-only debug context** stored on `exception.debug`.
  It is never part of the response. Use it for causes, stacks, database
  errors, tokens and other diagnostic material.
- `exposeDetails(info)` — **client-visible context** stored on
  `exception.exposedDetails`. The consuming HTTP exception filter serializes
  it as the top-level `details` object of the error body:

  ```json
  {
    "statusCode": 400,
    "message": "errors.workflow_invalid",
    "error": "BadRequest",
    "details": { "reason": "module_required", "moduleId": null }
  }
  ```

Both methods merge into their own bag and return `this` for chaining. They do
not populate each other: `exposeDetails()` never writes `debug`, and
`details()` never reaches the response. Keep client details additive, safe
and intentional — reasons, issues and the context a client needs to render
the error, never raw causes, stack traces, database errors or secrets.

```ts
throw new BadRequestDto("errors.workflow_invalid")
  .exposeDetails({ reason: "module_required" })
  .details({ cause: rawError });
```

## Middleware

```ts
import { BaseException } from "@wrk-t/ts-exc";

BaseException.use((exc, next) => {
  next();
});
```

## Generator

Regenerate all DTO files from the status-code map:

```bash
pnpm generate:dtos
```

## License

MIT
