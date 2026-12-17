# Tajeer Station — Multi-Portal Vehicle Rental Ecosystem *(Architecture Showcase)*

![Live](https://img.shields.io/badge/Live-tajeerstation.com-10B981?style=for-the-badge)
![React](https://img.shields.io/badge/React_19-TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![NDA](https://img.shields.io/badge/Client_Code-Protected_NDA-334155?style=for-the-badge)

> **Live Platform:** [https://tajeerstation.com](https://tajeerstation.com)  
> *Client commercial codebase is protected under NDA. This showcase summarizes the frontend architecture and system engineering contributions.*

## Multi-Portal Ecosystem Architecture

```mermaid
flowchart LR
  GW["Gateway Portal (tajeerstation.com)"] --> API["REST API Services + Axios Interceptors"]
  CUST["Customer Booking Portal (75 Files)<br/>Dual Map Engines · OTP · FCM"] --> API
  OFF["Fleet Office Portal (99 Files)<br/>Image Compression · Caching"] --> API
  FIG["Unified Figma Design System<br/>Shared across Web, iOS & Android"] -.-> GW & CUST & OFF
```

---
**Author:** [Ziad Sadawy](https://s3dawy.vercel.app) · [LinkedIn](https://linkedin.com/in/s3dawy)
