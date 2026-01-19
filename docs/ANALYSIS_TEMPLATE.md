# 📊 ANALYSIS.md - Week 6 N-Tier Architecture Analysis
## การวิเคราะห์และเปรียบเทียบ 4 Architectures (Week 3-6)

**ชื่อ-นามสกุล:** นายวรรธนะ คำมาลัย  
**รหัสนักศึกษา:** 67543210023-7
**วันที่ส่ง:** 19 มกราคม 2026

---

## คำถาม 1: เปรียบเทียบ 4 Architectures (15 คะแนน)

### ตารางเปรียบเทียบ

| ด้าน | Week 3 (Monolithic) | Week 4 (Layered) | Week 5 (Client-Server) | Week 6 (N-Tier) |
|------|---------------------|------------------|------------------------|-----------------|
| **Database** | SQLite | SQLite | SQLite | PostgreSQL |
| **Web Server** | Express (Embedded) | Express (Embedded) | Express (Separate) | Nginx (Reverse Proxy) |
| **Protocol** | HTTP | HTTP | HTTP/HTTPS | HTTPS (SSL/TLS) |
| **Separation Type** | Logical layers in 1 app | Presentation, Business, Data | Client-Server with Network | Client, Server, Database tiers |
| **Number of Processes** | 1 Process | 1 Process | 2 Processes | 3+ Processes (Nginx, Node, PostgreSQL) |
| **Network Required** | No | No | Yes (Client-Server) | Yes (Multi-tier) |
| **Scalability** | Poor (Single process) | Poor (Monolithic) | Good (Horizontal scaling) | Excellent (Independent scaling) |
| **Security Level** | Basic (No separation) | Basic (Within single app) | Good (Network isolation) | Very High (Dedicated tiers) |
| **Complexity** | Low | Medium | Medium | High |
| **Deploy Difficulty** | Easy (Single package) | Easy (Single package) | Medium (2 packages) | Hard (Multiple services, SSL) |
| **Development Speed** | Very Fast | Fast | Moderate | Slower (More components) |
| **Production Ready** | Not Suitable | Moderate | Good | Excellent |

### อธิบายเพิ่มเติม:

**Week 3 (Monolithic):**
```
- ข้อดีหลัก: 
  • ง่ายต่อการพัฒนาในช่วงแรก
  • ไม่มีการสื่อสารผ่านเครือข่าย (ไม่มี Network latency)
  • ง่ายต่อการ Debug (ทุกอย่างอยู่ในที่เดียว)
  
- ข้อเสียหลัก: 
  • ยากต่อการ Scale (ต้องบูต app ใหม่ทั้งหมด)
  • ความปลอดภัยต่ำ (ไม่มีการแยก concern)
  • การแก้ไขบั้ก 1 จุดต้อง Deploy ทั้ง app
  • ไม่เหมาะสำหรับทีมขนาดใหญ่
  
- เหมาะกับ: 
  • MVP และ Startup ในช่วงแรก
  • Prototype และ POC
  • Application ขนาดเล็ก
```

**Week 4 (Layered):**
```
- ข้อดีหลัก:
  • โค้ดมีการจัดระเบียบดีขึ้น (Presentation, Business, Data)
  • ง่ายต่อการ Understand code structure
  • ดูแล (Maintenance) ดีกว่า Monolithic
  • ยังรักษาความเร็วของ Monolithic ได้
  
- ข้อเสียหลัก:
  • ยังคงเป็น Monolithic (ต้อง Deploy ทั้งหมด)
  • ยังไม่สามารถ Scale แต่ละ layer ได้อย่างอิสระ
  • ยากต่อการทำ Unit testing ถ้า layers มีการเชื่อมโยงกัน
  • ไม่มี Network separation
  
- เหมาะกับ:
  • Project ขนาดกลาง (Medium size)
  • Team ขนาด 3-5 คน
  • Application ที่ต้องการ maintainability แต่ยังไม่ complex มาก
```

**Week 5 (Client-Server):**
```
- ข้อดีหลัก:
  • Client และ Server แยกออกมาได้ (ไม่ต้อง Deploy พร้อมกัน)
  • Frontend developer สามารถทำงานอิสระจาก Backend
  • Server สามารถ Scale ได้โดยไม่ต้องแก้ Client
  • มีการแยก Network (เริ่มมีความปลอดภัยมากขึ้น)
  
- ข้อเสียหลัก:
  • ต้องจัดการ Network communication
  • Backend ยังคงเป็น Monolithic
  • Database ยังรองรับ Client-Server เท่านั้น
  • Latency เพิ่มขึ้นจากการสื่อสารผ่านเครือข่าย
  
- เหมาะกับ:
  • Modern Web Applications
  • Project ที่มี Frontend และ Backend แยกกัน
  • Team ที่มี Frontend และ Backend specialist
```

**Week 6 (N-Tier):**
```
- ข้อดีหลัก:
  • Separation of concerns ที่ชัดเจน (Client, Server, Database)
  • สามารถ Scale แต่ละ tier อิสระ (Horizontal scaling)
  • ความปลอดภัยสูง (Database ไม่เปิดให้ Client เข้าถึงโดยตรง)
  • สามารถใช้ Reverse Proxy (Nginx) เพื่อ load balancing
  • ใช้ PostgreSQL ซึ่งมี reliability สูง
  • ใช้ HTTPS (SSL/TLS) เพื่อความปลอดภัยของข้อมูล
  
- ข้อเสียหลัก:
  • ความซับซ้อนเพิ่มขึ้น (ต้องจัดการหลาย processes)
  • ต้องจัดการ SSL certificate
  • Operational complexity สูง (ต้องมี DevOps expertise)
  • Deploy ยากกว่าเดิม
  • ต้อง Monitor หลาย services
  
- เหมาะกับ:
  • Production applications
  • E-commerce, Banking, Enterprise applications
  • Application ที่ต้องการ High availability
  • Project ที่มี team experiences ในการ manage infrastructure
```

---

## คำถาม 2: Quality Attributes Radar Chart (10 คะแนน)

### ตารางคะแนน (1-5 คะแนน)

| Quality Attribute | Week 3 | Week 4 | Week 5 | Week 6 | หมายเหตุ |
|-------------------|--------|--------|--------|--------|----------|
| **Performance** | 5 | 5 | 3 | 4 | Week 6 มี Nginx overhead แต่ได้ load balancing |
| **Scalability** | 1 | 1 | 3 | 5 | Week 6 scale ได้ทุก tier อิสระ |
| **Security** | 2 | 2 | 3 | 5 | Week 6 มี HTTPS, Network isolation, PostgreSQL |
| **Maintainability** | 2 | 4 | 3 | 4 | Week 4 ดี สำหรับโค้ด, Week 6 ซับซ้อนกว่า แต่ clear separation |
| **Testability** | 2 | 3 | 4 | 4 | Week 6 สามารถ test tier แต่ละตัวอิสระ |
| **Deployability** | 5 | 5 | 3 | 2 | Week 3-4 ง่าย, Week 6 ต้องจัดการ SSL, DB migration |
| **Availability** | 2 | 2 | 3 | 5 | Week 6 มี Nginx failover, Database redundancy |
| **Modifiability** | 2 | 3 | 3 | 4 | Week 6 แยก concern ชัดเจน, ทำให้เปลี่ยน tier เดียว |
| **รวม** | 21/40 | 25/40 | 26/40 | 33/40 | |

### คำอธิบายการให้คะแนน:

**Performance (ความเร็ว):**
```
- Week 3: 5 คะแนน เพราะ ไม่มี Network latency, ทุกอย่างอยู่ใน process เดียว, การเรียก function เร็ว
- Week 4: 5 คะแนน เพราะ ยังคง 1 process, layering ไม่ส่งผลกระทบต่อ performance
- Week 5: 3 คะแนน เพราะ มี Network latency ระหว่าง Client-Server, HTTP request-response cycle
- Week 6: 4 คะแนน เพราะ มี Nginx reverse proxy overhead, แต่ได้ประโยชน์จาก connection pooling, PostgreSQL efficiency
```

**Scalability (รองรับการขยาย):**
```
- Week 3: 1 คะแนน เพราะ ต้อง scale ทั้ง app พร้อมกัน, ไม่สามารถ scale concern เดียว
- Week 4: 1 คะแนน เพราะ ยังคงเป็น monolithic, ต้อง scale ทั้ง app, 1 database instance
- Week 5: 3 คะแนน เพราะ สามารถ scale backend ได้, แต่ database ยังเป็น bottleneck เดียว
- Week 6: 5 คะแนน เพราะ สามารถ scale Nginx, Node.js, PostgreSQL ได้อิสระ, ใช้ load balancing, read replicas
```

**Security (ความปลอดภัย):**
```
- Week 3: 2 คะแนน เพราะ ไม่มี separation, ทุกอย่างเข้าถึงได้ง่าย, ไม่มี HTTPS
- Week 4: 2 คะแนน เพราะ ยังคง HTTP, ไม่มี network isolation, logical layer เท่านั้น
- Week 5: 3 คะแนน เพราะ มี HTTPS, Client-Server separation, แต่ยังไม่มี application firewall
- Week 6: 5 คะแนน เพราะ HTTPS ทั้งหมด, Nginx firewall, Database ไม่เปิดให้ Client เข้าถึง, PostgreSQL authentication
```

**Maintainability (ความสะดวกในการดูแล):**
```
- Week 3: 2 คะแนน เพราะ logical layer เท่านั้น, การแก้ bug ต้อง deploy ทั้ง app
- Week 4: 4 คะแนน เพราะ clear layer separation, ง่ายในการหา code, แต่ยังคง monolithic deployment
- Week 5: 3 คะแนน เพราะ Frontend-Backend แยก, แต่ Backend ยังเป็น monolithic
- Week 6: 4 คะแนน เพราะ Tier แยกชัดเจน, สามารถ maintain แต่ละ tier อิสระ, ต้องมี DevOps knowledge
```

**Testability (ความสะดวกในการทดสอบ):**
```
- Week 3: 2 คะแนน เพราะ มี dependencies มากมาย, ต้อง test ทั้ง app
- Week 4: 3 คะแนน เพราะ layer separation ช่วยได้บ้าง, ยังมี dependencies เยอะ
- Week 5: 4 คะแนน เพราะ API ชัดเจน, สามารถ mock server ได้, unit test frontend ได้
- Week 6: 4 คะแนน เพราะ สามารถ test tier แต่ละตัวอิสระ, API contract testing, integration testing ชัดเจน
```

**Deployability (ความสะดวกในการ Deploy):**
```
- Week 3: 5 คะแนน เพราะ deploy ไฟล์เดียว, ไม่ต้อง setup infrastructure
- Week 4: 5 คะแนน เพราะ deploy ไฟล์เดียว, ไม่มี complexity เพิ่มเติม
- Week 5: 3 คะแนน เพราะ ต้อง deploy 2 services พร้อมกัน, ต้องจัดการ environment variables
- Week 6: 2 คะแนน เพราะ SSL certificate setup, Nginx config, Database migration, PostgreSQL installation, pm2 setup
```

**Availability (ความพร้อมใช้งาน):**
```
- Week 3: 2 คะแนน เพราะ ไม่มี redundancy, ถ้า app crash ทั้งหมด down
- Week 4: 2 คะแนน เพราะ ยังคง monolithic, ไม่มี failover mechanism
- Week 5: 3 คะแนน เพราะ สามารถ run multiple instances, แต่ database ยังเป็น single point of failure
- Week 6: 5 คะแนน เพราะ Nginx load balancing, multiple Node instances, PostgreSQL replication, health checks
```

---

## คำถาม 3: สถานการณ์การใช้งาน (10 คะแนน)

### สถานการณ์ A: Startup MVP

**Context:**
- งบประมาณ: 50,000 บาท
- ทีม: 2 คน (Junior developers)
- Timeline: 1 เดือน
- Users: 100 คน
- ความต้องการพิเศษ: ต้องการ feedback จากลูกค้าเร็ว

**Architecture ที่เลือก:** [X] Week 3 / [ ] Week 4 / [ ] Week 5 / [ ] Week 6

**เหตุผล:**
```
Week 3 (Monolithic) เป็นตัวเลือกที่ดีที่สุดสำหรับสถานการณ์นี้ เพราะ:

1. ทีมเล็ก: Junior developers 2 คน ต้องการงานที่ไม่ซับซ้อน, Monolithic ให้ overview code ทั้งหมดในที่เดียว
2. Timeline สั้น: 1 เดือน ต้องการ setup ง่าย, ไม่ต้อง deployment infrastructure
3. งบประมาณน้อย: ไม่ต้องเสียค่า server infrastructure เยอะ, SQLite ฟรี, ไม่ต้อง DevOps
4. Users น้อย: 100 คน ไม่ต้อง scale, 1 server ก็พอ
5. MVP ต้องการ quick feedback: Monolithic ง่ายในการแก้ไขและ deploy เพื่อ iterate

Risk: ถ้า product grow ขึ้น ต้อง refactor เป็น Layered หรือ Client-Server ในภายหลัง
```




```

---

### สถานการณ์ B: E-commerce Platform

**Context:**
- งบประมาณ: 2,000,000 บาท
- ทีม: 10 คน (Mixed experience)
- Timeline: 6 เดือน
- Users: 100,000 คน
- ความต้องการพิเศษ: รองรับ Flash Sale, Payment Gateway

**Architecture ที่เลือก:** [ ] Week 3 / [ ] Week 4 / [X] Week 5 / [ ] Week 6

**เหตุผล:**
```
Week 5 (Client-Server) เป็นการประนีประนอมที่ดีสำหรับสถานการณ์นี้ เพราะ:

1. ทีมขนาดกลาง: 10 คน สามารถแบ่ง Frontend (3 คน) และ Backend (7 คน) ได้
2. Timeline พอสมควร: 6 เดือน พอสำหรับการ setup Node.js + Vue/React + SQLite
3. งบประมาณเพียงพอ: สามารถ deploy บน cloud (AWS, Heroku) ได้ในราคาเบา
4. Users เยอะ: 100,000 แต่ยังสามารถ handle ด้วย horizontal scaling Node.js + load balancer
5. Flash Sale: สามารถ scale backend instances ขึ้น ปรับ API response caching

อาจ upgrade เป็น Week 6 ในภายหลังถ้า:
- ต้องการเพิ่ม security (Payment Gateway ต้อง HTTPS + Reverse Proxy)
- Database ต้อง Migration จาก SQLite เป็น PostgreSQL
- ต้องการ Nginx reverse proxy สำหรับ load balancing

Current: Week 5 เพียงพอ ใช้ HTTPS ผ่าน cloud provider (Let's Encrypt)
```




```

---

### สถานการณ์ C: Internal Company Tool

**Context:**
- งบประมาณ: 200,000 บาท
- ทีม: 3 คน (Mid-level)
- Timeline: 2 เดือน
- Users: 50 คน (พนักงานบริษัท)
- ความต้องการพิเศษ: ใช้งานภายในองค์กร, VPN

**Architecture ที่เลือก:** [ ] Week 3 / [X] Week 4 / [ ] Week 5 / [ ] Week 6

**เหตุผล:**
```
Week 4 (Layered) เป็นตัวเลือกที่ดี เพราะ:

1. ทีมเล็ก: 3 คน Mid-level developer สามารถจัดการ layered architecture ได้
2. Timeline สั้น: 2 เดือน Layered ไม่ต้องจัดการ deployment complexity
3. Users น้อย: 50 คน ไม่ต้อง scale, ตัวเดียว on-premise ก็พอ
4. VPN ใช้งานภายใน: ไม่ต้องเปิด HTTPS, security ผ่าน network layer
5. Simple requirement: CRM/HRM system ไม่ต้อง real-time, ไม่ต้อง Flash Sale handling
6. ราคา: SQLite ฟรี, 1 server ก็พอ

ไม่ต้องไป Week 5 เพราะ:
- ไม่ต้องแยก Frontend-Backend (เล็กเกินไป, user น้อย)
- ไม่ต้อง mobile app (internal tool only)
- deployment และ maintenance จะซับซ้อนมากขึ้น
```




```

---

### สถานการณ์ D: Banking Application

**Context:**
- งบประมาณ: 10,000,000 บาท
- ทีม: 20 คน (Senior + Mid)
- Timeline: 12 เดือน
- Users: 1,000,000 คน
- ความต้องการพิเศษ: Security Critical, Compliance, Audit logs

**Architecture ที่เลือก:** [ ] Week 3 / [ ] Week 4 / [ ] Week 5 / [X] Week 6

**เหตุผล:**
```
Week 6 (N-Tier) เป็น MUST-HAVE สำหรับสถานการณ์นี้ เพราะ:

1. ความปลอดภัยสูงสุด:
   - HTTPS ทั้งหมด (SSL/TLS certificates)
   - Nginx reverse proxy เป็นชั้น security แรก
   - Database ไม่เปิดให้ Client เข้าถึงโดยตรง (ผ่าน API Server เท่านั้น)
   - PostgreSQL ซัพพอร์ต role-based access control

2. Compliance Requirements:
   - Audit logging: Database tier เก็บ audit trail
   - Data integrity: PostgreSQL ให้ ACID transactions
   - Network isolation: VPC, firewall rules

3. Scalability:
   - 1,000,000 users ต้อง horizontal scaling
   - Nginx load balancing
   - Database replication + connection pooling
   - May scale to microservices ในภายหลัง

4. Team Experience:
   - 20 คน (senior) สามารถจัดการ N-Tier complexity ได้
   - DevOps team สามารถจัดการ infrastructure

5. Time & Budget:
   - 12 เดือน + 10M บาท = ให้การ invest ในการ setup infrastructure
   - มี time สำหรับ security audit, penetration testing

เหตุผลที่ยอมรับ Week 6 ถึงแม้ deploy จะยากกว่า:
- Risk ของ bank failure เนื่องจาก security หรือ scalability = สูงมาก
- Regulatory requirement = strict
- Brand damage cost >> deployment cost
```




```

---

## คำถาม 4: ประสบการณ์จากการทำ Lab (5 คะแนน)

### ก. ปัญหาที่พบในการทำ Week 6:

| # | ปัญหา | สาเหตุ | วิธีแก้ไข |
|---|-------|--------|----------|
| 1 | PostgreSQL ไม่ connect | port 5432 ไม่เปิด หรือ authentication ผิด | ตรวจ sudo systemctl status postgresql, psql -U postgres -d taskboard_db |
| 2 | Nginx config error | syntax ผิด หรือ path ไม่ถูก | nginx -t เพื่อ test config, ตรวจ error log: tail -f /var/log/nginx/error.log |
| 3 | SSL certificate issue | certificate path ผิด หรือ private key permission | openssl verify -CAfile /etc/ssl/certs/ca-bundle.crt cert.pem, chmod 600 |
| 4 | PM2 ไม่ restart Node.js | pm2 process ไม่ running หรือ crash | pm2 logs เพื่อดู error, pm2 restart all |
| 5 | CORS error จาก Frontend | Nginx proxy headers ไม่ถูก | เพิ่ม proxy_set_header ใน nginx.conf |

### ข. เวลาที่ใช้ในแต่ละส่วน:

| ส่วนงาน | เวลาที่คาด | เวลาจริง | หมายเหตุ |
|---------|-----------|---------|----------|
| ติดตั้ง PostgreSQL | 30 นาที | 45 นาที | ต้องเซ็ต password, create database, permissions |
| ติดตั้ง Nginx | 30 นาที | 40 นาที | ต้องเข้าใจ config syntax, reverse proxy setup |
| สร้าง SSL Certificate | 20 นาที | 25 นาที | openssl command, copy to correct path |
| Migrate Database | 20 นาที | 30 นาที | import init.sql, เสียเวลาเนื่องจากพลาดใน query |
| ตั้งค่า Nginx Config | 40 นาที | 60 นาที | debugging proxy, CORS headers, path rewrite |
| Testing | 40 นาที | 50 นาที | test API, test browser, debug SSL, CORS issues |
| **รวม** | 180 นาที (3 ชม.) | 250 นาที (4.2 ชม.) | ทำสำเร็จทั้งหมด |

### ค. สิ่งที่ได้เรียนรู้ใหม่:

```
1. Reverse Proxy Concept
   - Nginx ทำหน้าที่ gateway ระหว่าง client กับ backend
   - ขัน client ไม่รู้ IP address ของ backend server
   - สามารถ load balance ไปหลาย backend instances

2. SSL/TLS Certificates
   - HTTPS มีความสำคัญสำหรับ security
   - ต้องจัดการ certificate rotation, expiration
   - Browser trust certificate ผ่าน CA (Certificate Authority)

3. PostgreSQL vs SQLite
   - PostgreSQL เหมาะสำหรับ production (scalability, reliability)
   - SQLite เหมาะสำหรับ dev (simplicity, no setup)
   - SQL language เหมือนกัน แต่ migration path ต้องทำ

4. Port & Network Isolation
   - Nginx ฟัง port 80/443
   - Node.js ฟัง port 3000 (ไม่เปิดให้ public)
   - PostgreSQL ฟัง port 5432 (เฉพาะ localhost)
   - Network isolation ช่วยลด attack surface

5. Process Management (PM2)
   - pm2 สำคัญสำหรับ auto-restart application
   - restart on reboot
   - Log management, clustering
```

---

## คำถาม 5: Evolution Path (5 คะแนน)

### เมื่อไหร่ควร Evolve จาก Architecture หนึ่งไปอีกแบบ?

**จาก Monolithic → Layered:**
```
Trigger/เงื่อนไข:
1. Codebase เริ่มใหญ่ขึ้น (> 1000 lines) และหาก code ยาก
   - Solution: Organize code into layers (Presentation, Business, Data)
2. ต้องการ Unit testing แต่ dependencies ยุ่งเหยิง
   - Solution: Layer separation ช่วยให้ mock dependencies ได้ง่าย
3. Team ต่อต้อง code organization guidelines
   - Solution: Layered architecture ให้ clear structure
```

**จาก Layered → Client-Server:**
```
Trigger/เงื่อนไข:
1. ต้องการ separate Frontend development team (iOS, Android, Web)
   - Solution: API Server ทำหน้าที่ interface เดียว
2. Frontend complexity เพิ่มขึ้น (React, Vue, Angular)
   - Solution: Client-Server แยก concern ระหว่าง UI logic และ business logic
3. ต้องการ reuse backend API ใน multiple client applications
   - Solution: Backend API ทำให้ client-agnostic
```

**จาก Client-Server → N-Tier:**
```
Trigger/เงื่อนไข:
1. Security requirement เพิ่มขึ้น (Payment, Personal data)
   - Solution: Reverse proxy (Nginx) + HTTPS + Database isolation
2. Scalability issue เริ่มเห็น (Database เป็น bottleneck)
   - Solution: Add Nginx layer สำหรับ load balancing, connection pooling
3. การ manage infrastructure ต้องมี team dedicated
   - Solution: N-Tier architecture ต้อง DevOps expertise
```

**จาก N-Tier → Microservices:**
```
Trigger/เงื่อนไข:
1. Independent scaling: บาง service ต้อง scale เพิ่ม (e.g., payment vs reporting)
   - Solution: Microservices แยก service ให้ scale อิสระ
2. Team structure: ต้องการ organize team ตามขอบเขต business (order, payment, user)
   - Solution: Microservices align กับ team structure (Conway's Law)
3. Deployment frequency: ต้อง deploy บางส่วน บ่อยกว่า
   - Solution: Microservices แต่ละ deploy อิสระ ไม่ต้อง coordinate ทั้งหมด
```

### Decision Flowchart:

```
                              เริ่มโปรเจกต์ใหม่
                                    │
                                    ▼
                    ┌───────────────────────────────┐
                    │  ทีมมีประสบการณ์น้อย?             │
                    │  งบประมาณจำกัด?                │
                    │  Timeline สั้น?                 │
                    └───────────────┬───────────────┘
                                    │
                        ┌───────────┴───────────┐
                        │ Yes                   │ No
                        ▼                       ▼
                   [Monolithic]            ___________
                        │
            ┌───────────┴───────────┐
            │ โค้ดใหญ่ขึ้น?             │
            │ ต้องการ Testability?   │
            └───────────┬───────────┘
                        │
            ┌───────────┴───────────┐
            │ Yes                   │ No
            ▼                       │
       [Layered]                    │
            │                       │
    (ต่อให้ครบ...)
```

---

## คำถาม 6: บทเรียนสำคัญ (5 คะแนน)

### Top 3 บทเรียนจากการทำ Lab Week 3-6:

**บทเรียนที่ 1:**
```
หัวข้อ: Architecture Evolution - Simple to Complex Tradeoff
รายละเอียด: 
- Week 3 (Monolithic): ง่ายมาก ทำได้เร็ว แต่ยากต่อการ scale
- Week 4 (Layered): โค้ดจัดระเบียบดีขึ้น แต่ยังขึ้นต่อกัน
- Week 5 (Client-Server): แยก concern ได้, สามารถ scale horizontal, แต่ add complexity
- Week 6 (N-Tier): production-ready, secure, scalable, แต่ต้องมี DevOps expertise

จะนำไปใช้อย่างไร: 
- เลือก architecture ให้เหมาะสมกับ stage ของ project
- ไม่เสมอไป jump ไป complex architecture
- Evolution ตามที่ project grow ไป (Monolithic → Layered → Client-Server → N-Tier)
- ทำให้พยากรณ์ได้ว่าเมื่อไหร่ต้อง refactor
```

**บทเรียนที่ 2:**
```
หัวข้อ: Infrastructure as Code / Operations Knowledge Required
รายละเอียด:
- Week 6 ต้องทำงาน OS-level (Linux commands)
- ต้องเข้าใจ port, networking, firewall
- ต้องจัดการ service management (systemctl, pm2)
- ต้องเข้าใจ security (SSL, HTTPS, certificates)
- Developer ต้องมี DevOps knowledge บ้าง ไม่เช่นนั้นต้องขึ้นต่อ DevOps engineer

จะนำไปใช้อย่างไร:
- เรียนรู้ Docker, Kubernetes ต่อ (containerization ทำให้ deployment ง่ายขึ้น)
- เรียนรู้ IaC tools (Terraform, CloudFormation)
- สร้างหลาย environment (Dev, Staging, Production)
- Automate deployment (CI/CD)
```

**บทเรียนที่ 3:**
```
หัวข้อ: Test at Scale - Single Machine vs Real Environment
รายละเอียด:
- Week 3-4: ทดสอบใน single process, ง่ายมาก
- Week 5-6: ต้องทดสอบ network communication, multiple processes, database, web server
- Bug อาจ hidden ใน production (race condition, connection pooling, SSL issues)
- Unit test ไม่เพียงพอ ต้อง integration test, end-to-end test

จะนำไปใช้อย่างไร:
- ทำ end-to-end testing (Playwright, Cypress)
- ทำ load testing (JMeter, k6) ก่อน go live
- ตั้ง monitoring (logs, metrics) ตั้งแต่ design
- Staging environment ต้องเหมือน production
```
```

### ถ้าเริ่มทำใหม่ตั้งแต่ Week 3 จะทำอะไรต่างไป?

```
1. ทำความเข้าใจ architecture decision ก่อนเริ่มเขียนโค้ด
   - เลือก technology stack อย่างรอบคอบ
   - ไม่ serialization เลือก monolithic framework (e.g., Django, Rails) แต่เขียน modular code

2. เตรียม folder structure ตั้งแต่แรก
   - ตั้งแต่ Week 3 แล้ว จะเห็นจำเป็นต้อง organiz code
   - src/ folder, models/, controllers/, routes/, services/ ตั้งแต่เริ่ม

3. เขียน integration test / end-to-end test ตั้งแต่เริ่ม
   - Week 3 ขณะที่ scope เล็ก ยังง่ายที่จะเพิ่ม test
   - ซึ่งจะช่วยเมื่อ evolve ไป complex architecture
```

### ทักษะที่ได้พัฒนามากที่สุด:

| ทักษะ | ระดับก่อนทำ (1-5) | ระดับหลังทำ (1-5) | หมายเหตุ |
|-------|------------------|------------------|----------|
| Linux/Ubuntu | 2 | 4 | systemctl, service management, file permissions, user/group |
| Database (SQL) | 3 | 4 | PostgreSQL specific features, migration, connection pooling |
| Web Server (Nginx) | 1 | 3 | reverse proxy, load balancing, SSL configuration, redirect rules |
| Node.js/Express | 3 | 4 | layered architecture, middleware, error handling |
| REST API | 3 | 4 | API design, request/response handling, status codes, validation |
| Git/Version Control | 3 | 4 | branching, commit messages, .gitignore, collaboration |
| Networking | 2 | 4 | ports, protocols, TCP/IP, DNS, localhost vs external |
| Security (SSL/HTTPS) | 1 | 3 | certificate generation, HTTPS, encryption basics, key management |
| Architecture Thinking | 2 | 5 | layering, separation of concerns, scalability, deployment complexity |

### สิ่งที่ยังสับสนหรืออยากเรียนรู้เพิ่ม:

```
1. Docker & Container Orchestration
   - จะ deploy N-Tier architecture ได้ง่ายขึ้นหรือไม่?
   - Kubernetes cluster management

2. Microservices Architecture
   - เมื่อไหร่ deploy เป็น microservices?
   - Communication between services (gRPC, message queues)
   - Distributed tracing, logging

3. Cloud Platforms (AWS, Azure, GCP)
   - Managed database services (RDS for PostgreSQL)
   - Load balancers, auto-scaling groups
   - Infrastructure as Code (Terraform)
```

---

## 📸 Screenshots

### Screenshot 1: Services Status
```
$ systemctl status postgresql
$ systemctl status nginx
$ pm2 status
![alt text](image.png)
```

### Screenshot 2: HTTPS in Browser
```
![alt text](image-1.png)
```

### Screenshot 3: API Response
```
$ curl -k https://taskboard.local/api/tasks
![alt text](image-2.png)
```

### Screenshot 4: Task Board UI Working
```
![alt text](image-3.png)
```

### Screenshot 5: Create/Edit Task
```
![alt text](image-4.png)
```

---

## 🔗 Links

- **GitHub Repository:** https://github.com/FLUKEKh/week6-ntier
- **VM IP Address:** 192.168.56.101
- **API Endpoint:** https://taskboard.local/api

---

## ✅ Self-Check Before Submit

- [ ] ตารางเปรียบเทียบกรอกครบทุกช่อง
- [ ] Quality Attributes ให้คะแนนและอธิบายครบ
- [ ] สถานการณ์ 4 ข้อ ตอบครบทุกข้อ
- [ ] ปัญหาและวิธีแก้ไขระบุชัดเจน
- [ ] Evolution Path วาดครบ
- [ ] บทเรียนสำคัญ 3 ข้อ
- [ ] Screenshots ครบ 5 รูป
- [ ] Push ไป GitHub แล้ว

---

**หมายเหตุ:** เอกสารนี้มีน้ำหนัก **37.5%** ของคะแนนทั้งหมด โปรดตอบอย่างละเอียดและจริงใจ!

---

*ENGSE207 - Software Architecture - Week 6*  
*มหาวิทยาลัยเทคโนโลยีราชมงคลล้านนา*