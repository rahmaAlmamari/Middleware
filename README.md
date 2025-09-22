# Middleware in C#

## What is Middleware?

**Middleware** is like a pipeline of steps that every HTTP request goes through 
before reaching your controller (and also on the way back with the response).

- Each middleware can do something before passing the request along.

- It can also catch errors or modify the response on the way back.

**Think of it like airport security:**

1. You go through the scanner (one middleware).

2. They check your passport (another middleware).

3. If there’s a problem, they stop you and show a message (error middleware).

## Steps to Add Middleware?

1. **Create the Middleware Class**

- Middleware must have:

  - A _constructor_ that takes RequestDelegate next.
  - An _Invoke or InvokeAsync_ method that accepts HttpContext.

```csharp
public class MyMiddleware
{
    private readonly RequestDelegate _next;

    public MyMiddleware(RequestDelegate next)
    {
        _next = next;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        // Do something before
        Console.WriteLine("Request is starting...");

        await _next(context); // pass to next middleware

        // Do something after
        Console.WriteLine("Request has finished.");
    }
}
```

2. **Register the Middleware**

- In Program.cs :

```csharp
var app = builder.Build();

app.UseMiddleware<MyMiddleware>(); // Or app.UseMyMiddleware();

app.MapControllers();
app.Run();

```
