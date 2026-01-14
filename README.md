# Centralized Exception Handling in ASP.NET Core

This project demonstrates **multiple approaches to exception handling** in **ASP.NET Core Web API**, with a primary focus on a **custom centralized exception-handling middleware**.

It is designed to help understand:

* How exceptions flow through the ASP.NET Core pipeline
* Why middleware-based exception handling is preferred
* Alternatives such as built-in handlers and exception filters

---

## 🎯 Objective

To implement a **clean, centralized, and consistent error-handling mechanism** that:

* Catches unhandled exceptions globally
* Maps exceptions to appropriate HTTP status codes
* Returns a standardized JSON error response
* Logs errors centrally
* Avoids repetitive try-catch blocks in controllers

---

## 🏗️ Application Flow

```
HTTP Request
   ↓
Controller / Business Logic
   ↓
ExceptionMiddleware (Global Catch)
   ↓
Standardized JSON Error Response
```

---

## 🧩 Project Structure

```
ExceptionHandlingExample
│
├── Middleware
│   └── ExceptionMiddleware.cs
│
├── Models
│   └── ErrorResponse.cs
│
├── Controllers
│   └── *.cs
│
└── Program.cs
```

---

## 🧱 Custom Exception Middleware

### `ExceptionMiddleware`

This middleware intercepts **all unhandled exceptions** thrown during request processing.

### Key Responsibilities

* Wraps the entire request pipeline in a `try-catch`
* Logs the exception using `ILogger`
* Converts exceptions into meaningful HTTP responses
* Returns structured JSON output

---

### Exception → HTTP Status Mapping

| Exception Type                | HTTP Status Code          |
| ----------------------------- | ------------------------- |
| `KeyNotFoundException`        | 404 Not Found             |
| `UnauthorizedAccessException` | 401 Unauthorized          |
| `ArgumentException`           | 400 Bad Request           |
| Any other exception           | 500 Internal Server Error |

---

### Sample Error Response

```json
{
  "statusCode": 400,
  "message": "Invalid request parameter",
  "traceId": "a3f4b6c1-9b52-4d23-8c12-acde12345678"
}
```

---

## 📦 Error Response Model

### `ErrorResponse`

```csharp
public class ErrorResponse
{
    public int StatusCode { get; set; }
    public string Message { get; set; }
    public string TraceId { get; set; }
}
```

Ensures **consistent error structure** across all API responses.

---

## ⚙️ Middleware Registration (`Program.cs`)

```csharp
app.UseMiddleware<ExceptionMiddleware>();
```

🔹 Must be registered **early in the pipeline** to catch all downstream exceptions.

---

## 🔄 Alternative Approaches (Explained)

### 1️⃣ Built-in Exception Handler (Simple Use Case)

```csharp
app.UseExceptionHandler(appError =>
{
    appError.Run(async context =>
    {
        context.Response.StatusCode = 500;
        context.Response.ContentType = "application/json";

        await context.Response.WriteAsync(new
        {
            StatusCode = 500,
            Message = "Something went wrong"
        }.ToString());
    });
});
```

**Pros**:

* Very simple
* No custom middleware required

**Cons**:

* Limited control
* No exception type mapping
* No structured error model

---

### 2️⃣ Exception Filters (Not Fully Centralized)

```csharp
public class GlobalExceptionFilter : IExceptionFilter
{
    public void OnException(ExceptionContext context)
    {
        context.Result = new ObjectResult(new
        {
            Message = context.Exception.Message
        })
        {
            StatusCode = 500
        };
    }
}
```

Registration:

```csharp
builder.Services.AddControllers(options =>
{
    options.Filters.Add<GlobalExceptionFilter>();
});
```

**Limitations**:

* Only applies to MVC controllers
* Does not catch middleware-level exceptions
* Not ideal for full pipeline control

---

## ✅ Why Custom Middleware Is Preferred

| Approach            | Fully Centralized | Handles Middleware Errors | Flexible  |
| ------------------- | ----------------- | ------------------------- | --------- |
| Custom Middleware   | ✅ Yes             | ✅ Yes                     | ✅ High    |
| UseExceptionHandler | ⚠️ Partial        | ⚠️ Limited                | ❌ Low     |
| Exception Filters   | ❌ No              | ❌ No                      | ⚠️ Medium |

---

## ▶️ How to Run

1. Create a new ASP.NET Core Web API project
2. Add the `ExceptionMiddleware` and `ErrorResponse`
3. Register middleware in `Program.cs`
4. Run the application

```bash
dotnet run
```

---

## 🧪 Testing

* Throw exceptions inside controller actions
* Verify:

  * HTTP status code mapping
  * JSON error response
  * TraceId consistency

---

## 📌 Best Practices Demonstrated

* Centralized error handling
* Clean separation of concerns
* No try-catch in controllers
* Consistent API error responses
* Proper logging

---

## 👨‍💻 Author

**Mani Chandra Saparay**

---

## 📜 License

This project is intended for learning and demonstration purposes.
