# Contact Form Application

A **Spring Boot REST backend** that receives contact-form submissions from a
React frontend (a Virtual Assistant portfolio site). It exposes a single JSON
endpoint, has CORS configured, and emails the submission details on receipt.

## Tech stack

- Java, Spring Boot
- REST endpoint: `POST /api/contact`
- CORS via `@CrossOrigin`
- Email notification on submission

## How it works

The frontend sends the form data as JSON to `POST /api/contact` on the backend
(default `http://localhost:8080`). The backend receives the request, logs it,
and emails the submission details.

## Frontend integration

Point the contact form's submit handler at the backend:

```js
const handleSubmit = async (e) => {
  e.preventDefault();
  setIsSubmitting(true);
  try {
    const response = await fetch("http://localhost:8080/api/contact", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(formData),
    });
    if (!response.ok) throw new Error("Failed to submit form");
    setIsSubmitSuccessful(true);
    setFormData(initialState);
  } catch (error) {
    console.error("Error:", error);
    setIsSubmitSuccessful(false);
  } finally {
    setIsSubmitting(false);
  }
};
```

CORS is open by default; restrict it in `ContactController` when you know your
frontend origin:

```java
@CrossOrigin(origins = "http://localhost:5173") // your frontend URL
```

## Running locally

1. Start the backend: `mvn spring-boot:run` (serves on `http://localhost:8080`).
2. Start the frontend dev server (e.g. `npm run dev`).
3. Submit the form and confirm the backend logs the request and sends the email.

## Production notes

- Restrict `@CrossOrigin` to your deployed frontend origin.
- Serve over HTTPS.
- Use environment variables for the backend URL and mail credentials.