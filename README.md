# 💳 Stripe Payment Microservice  

Microservices-based **Stripe Payment Integration** system built with **Spring Boot**.  
Developed at **HulkHire Tech** to enable secure payment processing for the **HulkHire AI-based assessment platform**.  

---

## 🚀 Features  

- 🔗 End-to-End **Stripe Payment Gateway Integration**  
- 📊 **Payment Status Tracking** (CREATED, INITIATED, PENDING, SUCCESS, FAILED, etc.)  
- 📩 **Stripe Webhook Handling** with HMAC-SHA256 signature validation  
- 🛡️ Secure secrets management with **AWS Secrets Manager**  
- 🧩 Microservices Architecture (**Processing Service** + **Stripe Provider Service**)  
- 📨 Async event processing with **ActiveMQ**  
- 💥 Centralized error handling with custom error codes  
- 📈 Observability with **Spring Boot Actuator** & **Micrometer Tracing**  

---

## 🖥️ Tech Stack  

- **Languages**: Java  
- **Frameworks**: Spring Boot, Spring JDBC  
- **Database**: MySQL (AWS RDS)  
- **Cloud**: AWS EC2, RDS, Secrets Manager  
- **Messaging**: ActiveMQ  
- **Build Tool**: Maven  
- **Testing**: JUnit, Mockito  
- **Logging**: SLF4J + Logback  
- **Other Tools**: Lombok, Gson, ModelMapper  

---

## 🔄 Payment Flow  

1. **Client** requests payment initiation via **Processing Service**  
2. **Processing Service** stores transaction → calls **Stripe Provider**  
3. **Stripe Provider** creates **Checkout Session** via Stripe API  
4. **Stripe** sends **Webhook Notification** → validated by **Processing Service**  
5. **Processing Service** updates **Transaction Status** in DB  
6. **Client** retrieves **Final Payment Status**  

---

## 🛡️ Security  

- ✅ **HMAC-SHA256** validation for Stripe Webhooks  
- ✅ **API keys & DB credentials** secured in **AWS Secrets Manager**  
- ✅ **Centralized error handling** & custom error codes  

---

## 🏆 Achievements  

- 🌟 Designed & built modular **Payment Processing** and **Stripe Provider** services  
- 🥇 Implemented **reliable payment status tracking**  
- 🔒 Secured payment flows & webhook processing  
- 📡 Integrated **ActiveMQ** for async communication  
- ⭐ Awarded *STAR Performer of the Month* at **HulkHire Tech**  

---

## 🧪 Setup & Development  

### 1. Clone the repo

```bash
git clone https://github.com/rashiddshaikh/stripe-payment-microservice.git
cd rashiddshaikh-stripe-payment-microservice
```
### 2. Configure Environment
Update the following in application-dev.properties (or use AWS Secrets Manager):

```bash
spring.datasource.url=jdbc:mysql://localhost:3306/payments
spring.datasource.username=root
spring.datasource.password=your_password

stripe.api.key=your_stripe_api_key
```
### 3. Build & Run Services
Processing Service

```bash
cd processing-service-final
mvn clean install
mvn spring-boot:run
```
Stripe Provider Service

```bash
cd stripe-provider-final
mvn clean install
mvn spring-boot:run
```

---

## 📄 License  

This project is licensed under the **MIT License**.  

---

## ✍️ Author  

**Rashid Shaikh**  
🔗 GitHub: [@rashiddshaikh](https://github.com/rashiddshaikh)  
🔗 LinkedIn: [https://linkedin.com/in/rashidshaikh-dev](https://linkedin.com/in/rashidshaikh-dev)  
📧 Email: [rashidshaikh.dev@gmail.com](mailto:rashidshaikh.dev@gmail.com)  

---

## 🙏 Acknowledgments  

- [Stripe](https://stripe.com/) → for powerful payment APIs  
- [Spring Boot](https://spring.io/projects/spring-boot) → for rapid microservice development  
- [AWS](https://aws.amazon.com/) → for secure & scalable deployment  
- The **open-source community ❤️** for tools, libraries, and inspiration  
