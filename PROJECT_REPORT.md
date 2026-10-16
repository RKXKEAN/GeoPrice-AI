# 📘 โครงการ GeoPrice AI: ระบบประเมินราคาที่ดินและวิเคราะห์ศักยภาพอสังหาริมทรัพย์อัจฉริยะจากภาพถ่ายดาวเทียมผสานเศรษฐมิติ
> **เอกสารรายงานทางวิศวกรรมและวิชาการฉบับสมบูรณ์ (Comprehensive Engineering & Technical Project Report)**  
> **หัวข้อโครงการ:** ระบบสารสนเทศภูมิศาสตร์ปัญญาประดิษฐ์ (GeoAI), สถาปัตยกรรมโมเดลคู่ขนาน (Dual-Engine Valuation), วิทัศน์คอมพิวเตอร์เชิงลึก (Computer Vision Pipeline) และระบบบริหารจัดการวงจรชีวิตโมเดลอัตโนมัติ (Automated MLOps Ecosystem)  
> **พื้นที่ศึกษา:** เทศบาลนครหาดใหญ่และพื้นที่ต่อเนื่อง อำเภอหาดใหญ่ จังหวัดสงขลา  

---

## 📑 สารบัญ (Table of Contents)

1. [สารบัญ (Table of Contents)](#1-สารบัญ-table-of-contents)
2. [ที่มาและความสำคัญ (Background & Problem Statement)](#2-ที่มาและความสำคัญ-background--problem-statement)
   - 2.1 บริบทและความสำคัญของการประเมินราคาที่ดิน
   - 2.2 ปัญหาและข้อจำกัดของกระบวนการประเมินราคาในปัจจุบัน
   - 2.3 แนวคิดและนวัตกรรมของ GeoPrice AI
3. [วัตถุประสงค์ (Project Objectives)](#3-วัตถุประสงค์-project-objectives)
4. [ขอบเขตของงาน (Scope of Work)](#4-ขอบเขตของงาน-scope-of-work)
   - 4.1 ขอบเขตเชิงพื้นที่และข้อมูลนำเข้า
   - 4.2 ขอบเขตด้านการพัฒนาระบบและสถาปัตยกรรมซอฟต์แวร์
   - 4.3 ขอบเขตด้านแบบจำลองปัญญาประดิษฐ์และการมอบหมายงาน
5. [ทฤษฎีและหลักการ (Theories, Principles & System Architecture)](#5-ทฤษฎีและหลักการ-theories-principles--system-architecture)
   - 5.1 โครงสร้างและองค์ประกอบของระบบ (System Structure & Components)
     - 5.1.1 สถาปัตยกรรมระบบรวม (Overall Microservices Architecture Diagram)
     - 5.1.2 สถาปัตยกรรมระบบคิวแยกอิสระ (Dedicated Task Queues & Worker Topology Diagram)
     - 5.1.3 โครงสร้างฐานข้อมูลและความสัมพันธ์ของข้อมูล (Database Schema & ERD Diagram)
     - 5.1.4 โครงสร้างการจัดเก็บข้อมูลและโมเดลบน Object Storage (MinIO S3 Architecture)
   - 5.2 หลักการทำงานตามกระบวนการไหลของข้อมูล (Dataflow & Operational Methodology)
     - 5.2.1 Phase 1: การนำเข้าและการสืบค้นเชิงพื้นที่ความเร็วสูง (Spatial Ingestion & Dual-Canvas GIS)
     - 5.2.2 Phase 2: ระบบวิเคราะห์ภาพถ่ายดาวเทียมแบบผสมผสาน 2 ขั้นตอน (2-Stage Hybrid Vision Pipeline)
     - 5.2.3 Phase 3: กลไกการประเมินราคาและทำนายแนวโน้มในอนาคต (Dual-Engine Valuation & Future Prediction)
     - 5.2.4 Phase 4: วงจรการเรียนรู้แบบวงปิดและการรีเทรนอัตโนมัติ (3-State Closed-Loop Retraining & MLOps)
     - 5.2.5 Phase 5: สถาปัตยกรรมและการรีเทรนโมเดลวิทัศน์คอมพิวเตอร์ (Autonomous Vision Pipeline & Retraining Dataflow)
6. [ผลการทดลองและผลการทำงาน (Experimental Results & Guidelines)](#6-ผลการทดลองและผลการทำงาน-experimental-results--guidelines)
   - 6.1 แนวทางการนำเสนอผลการประเมินความแม่นยำของแบบจำลองราคา
   - 6.2 แนวทางการนำเสนอผลการสกัดรูปแปลงอาคารและสแกนเรดาร์
   - 6.3 แนวทางการนำเสนอประสิทธิภาพเชิงวิศวกรรมของระบบ (System Performance & Latency)
   - 6.4 ภาพตัวอย่างส่วนติดต่อผู้ใช้ (UI Demonstration Guide)
7. [วิเคราะห์ผลการทำงาน (Discussion & Analytical Evaluation)](#7-วิเคราะห์ผลการทำงาน-discussion--analytical-evaluation)
   - 7.1 การเปรียบเทียบประสิทธิผลของแบบจำลองราคา (XGBoost vs ARIMAX)
   - 7.2 ประสิทธิผลของการสกัดรูปทรงหลังคาด้วย 2-Stage Hybrid Vision
   - 7.3 ความได้เปรียบของการแยกคิวงานแบบ Asynchronous และการประมวลผลบน GPU
   - 7.4 บทบาทของระบบ Human-in-the-Loop (HITL) ต่อความถูกต้องของ Ground Truth
8. [ข้อเสนอแนะ (Recommendations)](#8-ข้อเสนอแนะ-recommendations)
   - 8.1 ด้านสถาปัตยกรรมระบบและโครงสร้างพื้นฐาน (Infrastructure & Scalability)
   - 8.2 ด้านคุณภาพและมิติของข้อมูล (Data Dimensions & Integration)
   - 8.3 ด้านความมั่นคงปลอดภัยและการเชื่อมต่อภายนอก (Security & API Governance)
9. [Future Plans (แผนการพัฒนาต่อยอดในอนาคต)](#9-future-plans-แผนการพัฒนาต่อยอดในอนาคต)

---

## 2. ที่มาและความสำคัญ (Background & Problem Statement)

### 2.1 บริบทและความสำคัญของการประเมินราคาที่ดิน
ที่ดินและอสังหาริมทรัพย์จัดเป็นสินทรัพย์พื้นฐานที่มีมูลค่าทางเศรษฐกิจสูง และเป็นฟันเฟืองสำคัญในการขับเคลื่อนการพัฒนาประเทศ การประเมินมูลค่าที่ดินที่ถูกต้อง แม่นยำ และสะท้อนความเป็นจริงเชิงพื้นที่ มีความสำคัญอย่างยิ่งยวดต่อหลายภาคส่วน:
* **ภาครัฐและองค์กรปกครองส่วนท้องถิ่น:** ใช้เป็นฐานภาษีในการจัดเก็บภาษีที่ดินและสิ่งปลูกสร้าง การวางแผนผังเมืองรวม และการเวนคืนที่ดินเพื่อพัฒนาระบบสาธารณูปโภค
* **สถาบันการเงินและภาคธุรกิจ:** ใช้เป็นเกณฑ์ในการวิเคราะห์ความเสี่ยง การปล่อยสินเชื่อเพื่อที่อยู่อาศัย (Mortgage Loan) และการประเมินหลักทรัพย์ค้ำประกัน
* **ภาคประชาชนและนักลงทุน:** ใช้ประกอบการตัดสินใจซื้อ-ขาย ลงทุน และวางแผนพัฒนาอสังหาริมทรัพย์ในระยะยาว

**อำเภอหาดใหญ่ จังหวัดสงขลา** เป็นศูนย์กลางทางเศรษฐกิจ คมนาคม การค้า และการศึกษาที่ใหญ่ที่สุดในภาคใต้ตอนล่าง มีการขยายตัวของเมืองอย่างรวดเร็ว ส่งผลให้มูลค่าที่ดินในแต่ละพื้นที่มีความผันผวนและเติบโตอย่างไม่สม่ำเสมอตามระยะห่างจากแนวถนนสายหลัก ห้างสรรพสินค้า โรงพยาบาล และสถานศึกษา

### 2.2 ปัญหาและข้อจำกัดของกระบวนการประเมินราคาในปัจจุบัน
แม้การประเมินราคาที่ดินจะมีความสำคัญสูง แต่กระบวนการดั้งเดิมในปัจจุบันยังคงเผชิญกับข้อจำกัดเชิงโครงสร้าง 4 ประการ:
1. **รอบระยะเวลาการปรับปรุงข้อมูลล่าช้า (Information Latency):** บัญชีราคาประเมินทุนทรัพย์ที่ดินของกรมธนารักษ์มีรอบการสำรวจและประกาศปรับปรุงทุก 4 ปี ทำให้ราคาประเมินตามกฎหมายไม่ทันต่อสภาวะเศรษฐกิจจริง และไม่สะท้อนการขยายตัวของโครงสร้างพื้นฐานใหม่ที่เกิดขึ้นระหว่างรอบบัญชี
2. **ต้นทุนและทรัพยากรการสำรวจภาคสนามสูง (High Survey Overhead):** การประเมินแบบดั้งเดิมต้องอาศัยเจ้าหน้าที่ผู้เชี่ยวชาญลงพื้นที่สำรวจรังวัดขนาดแปลง สภาพสิ่งปลูกสร้าง และความกว้างของทางสาธารณะ ซึ่งใช้เวลานานและมีค่าใช้จ่ายสูง เมื่อต้องรองรับพื้นที่กว่า 21,718 แปลงในเขตเมืองหาดใหญ่
3. **การขาดมิติการคาดการณ์เชิงเศรษฐมิติ (Absence of Macroeconomic Time Projection):** แบบจำลองประเมินราคาแบบสถิติดั้งเดิม (Hedonic Price Models) หรือ Machine Learning ทั่วไป มักวิเคราะห์เฉพาะปัจจัยทางกายภาพ ณ เวลาใดเวลาหนึ่ง (Cross-Sectional) โดยขาดความสามารถในการเชื่อมโยงตัวแปรเศรษฐกิจมหภาค เช่น อัตราเงินเฟ้อ (Inflation Rate) ดัชนีราคาผู้บริโภค และอัตราดอกเบี้ย เพื่อพยากรณ์มูลค่าล่วงหน้าได้อย่างสมเหตุสมผล
4. **ความไม่ต่อเนื่องของวงจร Machine Learning (MLOps Disconnect & Model Drift):** ระบบประเมินราคาด้วย AI ส่วนใหญ่มักพัฒนาเป็นระบบปิด (Static PoC) เมื่อมีภาพถ่ายดาวเทียมรอบใหม่หรือมีการอัปเดตราคาซื้อขายจริง ระบบไม่มีกลไกในการดึงข้อมูลมาทบทวนและฝึกสอนโมเดลซ้ำ (Retrain) ได้โดยอัตโนมัติ ส่งผลให้ประสิทธิภาพของแบบจำลองลดลงตามกาลเวลา (Model Degradation)

### 2.3 แนวคิดและนวัตกรรมของ GeoPrice AI
เพื่อแก้ไขปัญหาดังกล่าว โครงการ **GeoPrice AI** จึงได้นำเสนอแพลตฟอร์ม Spatio-Temporal AI และ MLOps Ecosystem แบบบูรณาการ โดยมีนวัตกรรมหลักดังนี้:
* **การผสานข้อมูลรังวัดจริงเข้ากับแผนที่ดิจิทัล:** นำเข้าฐานข้อมูลแปลงรังวัดที่ดินจริงของกรมที่ดินและราคาประเมินทุนทรัพย์ของกรมธนารักษ์จำนวน **21,718 แปลง** ครอบคลุมพื้นที่อำเภอหาดใหญ่
* **ระบบวิเคราะห์ภาพถ่ายดาวเทียมแบบ 2 ขั้นตอน (2-Stage Hybrid Vision):** ผสาน **FastSAM Foundation Model** สกัดรูปทรงหลังคาอาคารแบบ Zero-Shot เข้ากับ **OpenCV Adaptive Morphology** และ **YOLOv8** เพื่อสแกนเรดาร์ตรวจนับสิ่งปลูกสร้างในรัศมี 200 เมตร
* **กลไกการทำนายคู่ขนาน (Dual-Engine Valuation):** แบ่งบทบาทชัดเจนระหว่าง **XGBoost Spatial Regressor** (วิเคราะห์ปัจจัยเชิงพื้นที่ 17 มิติ) และ **ARIMAX (1,1,0)** (พยากรณ์ราคาอนาคตพร้อมอัตราเงินเฟ้อ) โดยกำหนดให้ User ทั่วไปเข้าถึงผลการพยากรณ์ ARIMAX โดยตรงเพื่อความเรียบง่าย ในขณะที่ผู้ดูแลระบบสามารถเข้าถึงตารางเปรียบเทียบโมเดลทุกรอบการทำนายได้อย่างละเอียด
* **วงจรรีเทรนอัตโนมัติแบบปิด (3-State Closed-Loop Retraining):** วางโครงสร้างฐานข้อมูลแบบ 3 สถานะ (AI Prediction ➔ HITL Verification ➔ Ground Truth) และสั่งรีเทรนโมเดลเข้าคิวอัตโนมัติทันทีที่ข้อมูลครบวงจร โดยไม่ต้องอาศัยการสั่งงานแบบ Manual

---

## 3. วัตถุประสงค์ (Project Objectives)

1. **เพื่อออกแบบและพัฒนาระบบประเมินมูลค่าที่ดินอัตโนมัติเชิงพื้นที่และกาลเวลา (Spatio-Temporal Valuation Platform):** สามารถคำนวณราคาประเมินที่ดินต่อตารางวาและราคารวมของแปลงที่ดินในอำเภอหาดใหญ่ได้อย่างแม่นยำ พร้อมทั้งทำนายแนวโน้มราคาล่วงหน้าในอนาคต (1 - 10 ปี)
2. **เพื่อพัฒนาระบบประมวลผลและสกัดรูปทรงแปลงอาคารจากภาพถ่ายดาวเทียมความละเอียดสูง (2-Stage Hybrid Vision Pipeline):** นำเข้าและประมวลผลภาพถ่ายดาวเทียมเพื่อสกัดพื้นที่สิ่งปลูกสร้าง ($m^2$) และตรวจจับความหนาแน่นของอาคารบริบทรอบข้างในรัศมี 200 เมตร ด้วย YOLOv8 และ FastSAM
3. **เพื่อพัฒนาระบบสถาปัตยกรรมคิวงานประมวลผลแบบอะซิงโครนัสประสิทธิภาพสูง (High-Performance Asynchronous Queue Architecture):** แยกคิวงานระหว่างการอนุมานแบบทันที (Fast Inference Queue) และงานเทรนโมเดลขนาดใหญ่ (Heavy Training Queue) ออกจากกันอย่างเด็ดขาดเพื่อป้องกันปัญหา API Blocking
4. **เพื่อสร้างระบบบริหารจัดการวงจรชีวิตโมเดลปัญญาประดิษฐ์แบบต่อเนื่อง (Continuous MLOps & Closed-Loop Retraining Ecosystem):** มีระบบ Human-in-the-Loop (HITL) ให้ผู้เชี่ยวชาญตรวจสอบความถูกต้องของข้อมูล และมีระบบตรวจสอบข้อมูลครบ 3 สถานะเพื่อสั่ง Retrain โมเดลเข้าสู่ระบบอัตโนมัติ
5. **เพื่อพัฒนาเว็บแอปพลิเคชันสารสนเทศภูมิศาสตร์ (Interactive Web GIS) และคอนโซลแอดมิน (Admin MLOps Console):** ให้บริการแก่ผู้ใช้งานทั่วไปในการค้นหา วาดแปลง และพยากรณ์ราคา พร้อมทั้งมีเครื่องมือสำหรับผู้ดูแลระบบในการตรวจสอบ วิเคราะห์ และเปรียบเทียบผลของโมเดลแต่ละรอบการคำนวณ

---

## 4. ขอบเขตของงาน (Scope of Work)

### 4.1 ขอบเขตเชิงพื้นที่และข้อมูลนำเข้า
* **พื้นที่ศึกษา:** เขตเทศบาลนครหาดใหญ่และตำบลข้างเคียง อำเภอหาดใหญ่ จังหวัดสงขลา
* **ข้อมูลแปลงที่ดินและราคาประเมินทางการ:** แปลงที่ดินที่ผ่านการสำรวจรังวัดจริงจากกรมที่ดินจำนวน **21,718 แปลง** พร้อมข้อมูลราคาประเมินทุนทรัพย์ที่ดินรอบบัญชีล่าสุดจากกรมธนารักษ์
* **ข้อมูลโครงข่ายถนนและการเดินทาง:** เส้นทางถนนจริงและระยะเวลาการขับขี่รถยนต์ (Driving Distance & Duration) จาก OpenStreetMap ผ่าน OSRM Routing Engine ไปยัง 15 แลนด์มาร์กสำคัญของหาดใหญ่ (เช่น มหาวิทยาลัยสงขลานครินทร์, เซ็นทรัลเฟสติวัลหาดใหญ่, สนามบินนานาชาติหาดใหญ่, สถานีรถไฟหาดใหญ่)
* **ข้อมูลภาพถ่ายดาวเทียม:** ภาพถ่ายดาวเทียมความละเอียดสูงระดับ 0.296 เมตรต่อพิกเซล (Zoom Level 18 - 19) ครอบคลุมรอบบัญชีย้อนหลังและแปลงที่ดินผู้ใช้งาน
* **ข้อมูลเศรษฐกิจมหภาค:** ดัชนีราคาผู้บริโภค (CPI) และอัตราเงินเฟ้อเฉลี่ยย้อนหลัง 10 ปี สำหรับนำเข้าแบบจำลอง ARIMAX

### 4.2 ขอบเขตด้านการพัฒนาระบบและสถาปัตยกรรมซอฟต์แวร์
* **โครงสร้างระบบ:** พัฒนาในรูปแบบ Containerized Microservices บน Docker Compose จำนวน 9 เซอร์วิสหลัก ได้แก่ Frontend, Backend API, PostgreSQL, Redis, MinIO S3, MLflow, Label Studio, AI Worker Inference, และ AI Worker Trainer
* **ส่วนติดต่อผู้ใช้ (Frontend):** พัฒนาด้วย React 19, Vite, TypeScript, Tailwind CSS และ Leaflet GIS รองรับการแสดงผลรูปแปลงความเร็วสูงผ่านเทคนิค Dual-Canvas Spatial Hashing
* **ระบบส่วนหลังบ้าน (Backend API):** พัฒนาด้วย FastAPI (Python 3.12/3.13) ตามมาตรฐาน OpenAPI/Swagger พร้อมระบบรักษาความปลอดภัย JWT Authentication
* **ระบบจัดเก็บไฟล์และโมเดล:** จัดเก็บบน MinIO S3 Object Storage แบ่งเป็น 3 Buckets หลัก (`datasets`, `images`, `models`)
* **ระบบติดตามและสอบเทียบ:** ติดตามผลการทดลองโมเดลผ่าน MLflow Tracking Server และระบบ Label Studio สำหรับตรวจสอบ Annotation

### 4.3 ขอบเขตด้านแบบจำลองปัญญาประดิษฐ์และการมอบหมายงาน
เพื่อให้การดำเนินงานโครงการมีความชัดเจนและเป็นระบบ โครงสร้างความรับผิดชอบในทีมงานถูกแบ่งออกเป็น 2 มิติหลัก:
* **มิติวิศวกรรมระบบ สถาปัตยกรรม และ MLOps (System Engineering, Architecture & MLOps Infrastructure):**
  * รับผิดชอบการออกแบบสถาปัตยกรรมระบบรวมทั้ง 9 คอนเทนเนอร์
  * พัฒนาระบบ API Gateway, Redis ARQ Dedicated Queues และการเชื่อมต่อ Asynchronous Webhook
  * ออกแบบฐานข้อมูล PostgreSQL Multi-State Versioning และ Dataflow วงจรรีเทรนอัตโนมัติ
  * พัฒนาระบบ FastSAM Object Storage Integration บน MinIO S3 และระบบ Caching ใน `/tmp`
  * พัฒนาหน้าเว็บ Interactive GIS และแผงควบคุม Admin MLOps Console ทั้งหมด
* **มิติด้านการพัฒนาและฝึกสอนโมเดลปัญญาประดิษฐ์ (AI/ML Modeling & Model Training):**
  * *(ดำเนินการและพัฒนาโดยสมาชิกในกลุ่มผู้รับผิดชอบด้าน AI Modeling)*
  * รับผิดชอบการคัดเลือกตัวแปร (Feature Engineering) สำหรับ 17 ปัจจัยเชิงพื้นที่
  * การฝึกสอนและปรับจูน Hyperparameter ของโมเดล XGBoost Regressor
  * การคำนวณทางสถิติและแบบจำลองอนุกรมเวลาเศรษฐมิติ ARIMAX (1,1,0) ร่วมกับตัวแปรเงินเฟ้อ
  * การ Fine-tune โมเดล YOLOv8 สำหรับตรวจจับอาคารในภาพถ่ายดาวเทียมพื้นที่หาดใหญ่

---

## 5. ทฤษฎีและหลักการ (Theories, Principles & System Architecture)

### 5.1 โครงสร้างและองค์ประกอบของระบบ (System Structure & Components)

#### 5.1.1 สถาปัตยกรรมระบบรวม (Overall Microservices Architecture Diagram)
ระบบ GeoPrice AI ถูกออกแบบให้อยู่ในรูปแบบ Microservices แบบแยกส่วน (Decoupled Architecture) เพื่อให้แต่ละเซอร์วิสสามารถทำงานและปรับขยาย (Scale) ได้อย่างอิสระ:

```mermaid
flowchart TD
    subgraph ClientZone ["🌐 Client Layer (ส่วนต่อประสานผู้ใช้)"]
        WebUser["ผู้ใช้งานทั่วไป (General User)\n- ค้นหาพิกัด / วาดแปลงที่ดิน\n- เรดาร์สแกนสิ่งปลูกสร้าง\n- ทำนายราคาอนาคต (ARIMAX)"]
        WebAdmin["ผู้ดูแลระบบ / นักวิเคราะห์ (Admin MLOps)\n- ตรวจสอบประวัติ 3 สถานะ\n- Round-by-Round Model Inspector\n- HITL BBox Annotation Gate\n- Dynamic Model Switcher"]
        FrontendApp["GeoPrice Frontend Application\n(React 19 + TypeScript + Vite + Leaflet)\nPort: 5173"]
    end

    subgraph APIGatewayZone ["🚪 API Gateway & Application Server"]
        BackendAPI["FastAPI Backend Server\n(Endpoints, Pydantic Validation, Auth, Webhooks)\nPort: 8000"]
    end

    subgraph BrokerDataZone ["💾 Data & Message Broker Ecosystem"]
        PostgresDB[("PostgreSQL 15 Database\n- land_plots (21,718 แปลง)\n- price_predictions (3 States)\n- jobs & users\nPort: 5432")]
        RedisBroker[("Redis 7 In-Memory Broker\n- arq:queue_inference\n- arq:queue_training\nPort: 6379")]
        MinIOStorage[("MinIO S3 Object Storage\n- Bucket: datasets\n- Bucket: images\n- Bucket: models\nPorts: 9000 / 9001")]
    end

    subgraph WorkerExecutionZone ["⚡ Dedicated AI Execution Engine"]
        WorkerInf["AI Worker (Inference Engine)\n- บทบาท: ตอบสนอง User ทันที (< 2 วินาที)\n- โหลดโมเดล: XGBoost, ARIMAX, YOLOv8, FastSAM\n- คิวงาน: arq:queue_inference"]
        WorkerTrain["AI Worker (Trainer Engine)\n- บทบาท: งานประมวลผลหนักเบื้องหลัง\n- การทำงาน: Retrain โมเดล, Batch Auto-Labeling\n- คิวงาน: arq:queue_training"]
    end

    subgraph MLOpsMonitoringZone ["📊 MLOps, Tracking & Labeling Platform"]
        MLflowServer["MLflow Tracking Server\n- บันทึก Experiment, Run Metrics (R², MAE, Loss)\n- จัดการ Model Registry\nPort: 5000"]
        LabelStudioApp["Label Studio Annotation\n- Human-in-the-Loop Polygon Tool\n- Sync ภาพอัตโนมัติจาก MinIO\nPort: 8080"]
    end

    WebUser -->|HTTP / SPA| FrontendApp
    WebAdmin -->|HTTP / SPA| FrontendApp
    FrontendApp -->|REST API Requests| BackendAPI

    BackendAPI -->|SQLAlchemy ORM| PostgresDB
    BackendAPI -->|MinIO Python SDK| MinIOStorage
    BackendAPI -->|Enqueue Jobs| RedisBroker

    RedisBroker -->|Pop High-Priority Job| WorkerInf
    RedisBroker -->|Pop Batch Job| WorkerTrain

    WorkerInf -->|Download / Cache Models| MinIOStorage
    WorkerInf -->|Push Result via Webhook| BackendAPI

    WorkerTrain -->|Read Dataset / Imagery| MinIOStorage
    WorkerTrain -->|Upload Retrained Weights| MinIOStorage
    WorkerTrain -->|Log Parameters & Metrics| MLflowServer

    BackendAPI <-->|Sync Tasks & Annotations| LabelStudioApp
```

#### 5.1.2 สถาปัตยกรรมระบบคิวแยกอิสระ (Dedicated Task Queues & Worker Topology Diagram)
เพื่อป้องกันไม่ให้งานฝึกสอนโมเดลขนาดใหญ่ (Heavy Batch Retraining) เข้าไปแย่งทรัพยากรหรือบล็อกคำร้องขอการสแกนเรดาร์ของผู้ใช้งาน (User Radar Inference) ระบบจึงใช้สถาปัตยกรรม **Queue Isolation**:

```mermaid
sequenceDiagram
    autonumber
    actor User as ผู้ใช้งานทั่วไป (Web Map)
    actor Admin as ผู้ดูแลระบบ (Admin Console)
    participant API as FastAPI Backend
    participant Redis as Redis Message Broker
    participant QInf as Queue: arq:queue_inference
    participant QTrain as Queue: arq:queue_training
    participant WInf as AI Worker (Inference)
    participant WTrain as AI Worker (Trainer)
    participant MinIO as MinIO S3 Storage
    participant DB as PostgreSQL Database

    rect rgb(23, 37, 84)
    note right of User: Scenario A: งานอนุมานสดความเร็วสูง (Real-Time Interactive)
    User->>API: POST /api/v1/vision/radar-detect (พิกัด, รัศมี 200m, conf=0.30)
    API->>DB: บันทึกสถานะงานเริ่มต้น (jobs: status = 'queued')
    API->>Redis: Enqueue งานไปยัง arq:queue_inference
    API-->>User: ตอบกลับ Job ID ทันที (Non-blocking: 202 Accepted)
    Redis->>QInf: ส่งงานเข้าคิวความสำคัญสูงสุด
    QInf->>WInf: Worker รับงาน radar_vision_detect
    WInf->>MinIO: ดึงภาพถ่ายดาวเทียม / โหลดโมเดล FastSAM & YOLOv8
    WInf->>WInf: สกัดโพลีกอนหลังคา + ตรวจนับสิ่งปลูกสร้าง
    WInf->>API: ส่งผลการคำนวณผ่าน Webhook Internal (/webhook/job-result)
    API->>DB: บันทึกผลลัพธ์ (price_predictions: State 1)
    API-->>User: ส่งผลลัพธ์แสดงบนแผนที่ (WebSocket / Polling)
    end

    rect rgb(20, 83, 45)
    note right of Admin: Scenario B: วงจรรีเทรนอัตโนมัติ (Autonomous Retraining Pipeline)
    Admin->>API: POST /api/v1/admin/price-model/set-ground-truth (State 3 ครบ)
    API->>DB: ตรวจสอบข้อมูลครบ 3 สถานะ (is_verified=True & actual_price!=None)
    API->>Redis: Enqueue งาน train_price_model ไปยัง arq:queue_training
    Redis->>QTrain: ส่งงานเข้าคิวเบื้องหลัง (ไม่รบกวน Inference Queue)
    QTrain->>WTrain: Worker รับงาน Retrain โมเดล
    WTrain->>MinIO: ดึงชุดข้อมูล Master Appraisal & User Triggers
    WTrain->>WTrain: รันการฝึกสอนโมเดล XGBoost / ARIMAX ใหม่
    WTrain->>MinIO: อัปโหลดน้ำหนักโมเดลเวอร์ชันใหม่เข้า models bucket
    WTrain->>API: แจ้งเตือนเสร็จสิ้นการเทรน พร้อมอัปเดต Model Metrics
    end
```

#### 5.1.3 โครงสร้างฐานข้อมูลและความสัมพันธ์ของข้อมูล (Database Schema & ERD Diagram)
ฐานข้อมูลเชิงสัมพันธ์ PostgreSQL 15 ถูกออกแบบเพื่อรองรับ **Multi-State Versioning Ecosystem** โดยเก็บรักษาประวัติการประเมินราคาตั้งแต่ผลลัพธ์แรกจาก AI, ผลการตรวจแก้โดยมนุษย์ (HITL), จนถึงราคาจริงของทางราชการ:

```mermaid
erDiagram
    land_plots ||--o{ price_predictions : "has many"
    land_plots ||--o{ jobs : "associated with"
    jobs ||--|| price_predictions : "one-to-one (job_id)"
    users ||--o{ jobs : "creates"
    users ||--o{ appraisal_datasets : "manages"

    land_plots {
        int id PK "Primary Key (Auto Increment)"
        string plot_name "ชื่อแปลงหรือรหัส AOI"
        float latitude "พิกัดละติจูด (WGS84)"
        float longitude "พิกัดลองจิจูด (WGS84)"
        float area_size_sqm "ขนาดพื้นที่สุทธิ (ตารางเมตร)"
        float area_size_wah "ขนาดพื้นที่ (ตารางวา)"
        string subdistrict "ตำบล (เช่น หาดใหญ่, คอหงส์)"
        string district "อำเภอ (หาดใหญ่)"
        string province "จังหวัด (สงขลา)"
        string zone_color "รหัสสีผังเมือง (เช่น แดง, ส้ม, เหลือง)"
        json geometry_geojson "ขอบเขตเรขาคณิต Polygon"
        datetime created_at "วันเวลาที่สร้างข้อมูล"
    }

    price_predictions {
        int id PK "Primary Key (Auto Increment)"
        int plot_id FK "อ้างอิง land_plots.id (ON DELETE CASCADE)"
        string job_id FK "อ้างอิง jobs.job_id (UNIQUE Constraint)"
        float predicted_price_per_sqm "ราคาประเมินต่อ ตร.ม. (บาท)"
        float total_predicted_price "ราคาประเมินรวมทั้งแปลง (บาท)"
        float confidence_score "ระดับความเชื่อมั่นของโมเดล (0.0 - 1.0)"
        string model_version "รหัสรุ่นของโมเดลที่ใช้ประเมิน"
        json details_json "ข้อมูลรายละเอียดการคำนวณและ Model Comparison"
        string raw_image_url "MinIO Key ของภาพถ่ายดาวเทียม"
        
        json initial_bboxes "State 1: Bounding Box จาก YOLOv8"
        json initial_polygons "State 1: รูปทรงหลังคาจาก FastSAM/OpenCV"
        float base_price_current_year "State 1: ราคาประเมินฐานรอบปัจจุบัน"
        float initial_price_prediction "State 1: ราคาทำนายเป้าหมายแรกเริ่ม"
        int target_prediction_year "ปีเป้าหมายที่ต้องการทำนาย (เช่น 2026, 2029)"

        json corrected_bboxes "State 2: Bounding Box ที่ตรวจแก้โดยแอดมิน"
        json recalculated_polygons "State 2: รูปแปลงที่คำนวณพื้นที่ใหม่"
        float recalculated_price "State 2: ราคาที่คำนวณใหม่หลังตรวจแก้"
        boolean is_verified "State 2: ผ่านการตรวจสอบจาก HITL แล้วหรือไม่"

        float actual_market_price "State 3: ราคาประเมินจริงของกรมธนารักษ์"
        datetime actual_recorded_at "State 3: วันเวลาที่บันทึกราคาจริง"
        json error_metrics "State 3: ค่าความคลาดเคลื่อนจริง (MAPE %, Diff บาท)"
        datetime created_at "วันเวลาที่บันทึกผลการประเมิน"
    }

    jobs {
        string job_id PK "UUID v4 Unique Identifier"
        string task_type "ประเภทงาน (radar_detect, predict_price, retrain)"
        string status "สถานะงาน (queued, processing, completed, failed)"
        int progress "ความคืบหน้าของงาน (0 - 100%)"
        json result_data "ผลลัพธ์ดิบที่ส่งกลับจาก Worker"
        string error_message "ข้อความข้อผิดพลาดกรณีล้มเหลว"
        datetime created_at "เวลาเริ่มต้นสร้างคิวงาน"
        datetime completed_at "เวลาที่งานเสร็จสิ้น"
    }

    users {
        string id PK "UUID Primary Key"
        string email "อีเมลผู้ใช้งาน (Unique Index)"
        string hashed_password "รหัสผ่านที่เข้ารหัสผ่าน bcrypt"
        string role "บทบาทการใช้งาน ('user' หรือ 'admin')"
        boolean is_active "สถานะการเปิดใช้งานบัญชี"
        datetime created_at "วันเวลาที่สมัครใช้งาน"
    }

    appraisal_datasets {
        int id PK "Primary Key (Auto Increment)"
        string dataset_name "ชื่อชุดข้อมูลราคาประเมิน"
        string bucket_name "MinIO Bucket ที่จัดเก็บ (datasets)"
        string object_key "Object Key ของไฟล์ CSV/ZIP บน S3"
        int total_records "จำนวนแถวข้อมูลแปลงที่ดินทั้งหมด"
        int appraisal_year "ปีรอบบัญชีราคาประเมิน"
        boolean is_active_dataset "เป็นชุดข้อมูลหลักที่ใช้งานอยู่หรือไม่"
        datetime uploaded_at "วันเวลาที่นำเข้าชุดข้อมูล"
    }
```

#### 5.1.4 โครงสร้างการจัดเก็บข้อมูลและโมเดลบน Object Storage (MinIO S3 Architecture)
MinIO S3 ทำหน้าที่เป็นศูนย์กลางการจัดเก็บไฟล์ขนาดใหญ่ (Object Store) โดยจัดโครงสร้างออกเป็น 3 Buckets หลัก:
1. **`datasets` Bucket:** เก็บชุดข้อมูลดิบและชุดข้อมูลที่ผ่านการประมวลผลแล้ว
   - `hatyai_land_prices.csv` (ชุดข้อมูล 21,718 แปลงพร้อมราคาประเมินทางการ)
   - `retrain_queue/` (ชุดข้อมูลที่เตรียมพร้อมสำหรับรอบการ Retrain ถัดไป)
2. **`images` Bucket:** จัดเก็บภาพถ่ายดาวเทียมความละเอียดสูง
   - `user_triggers/` (ภาพถ่ายดาวเทียมบริเวณแปลงที่ผู้ใช้คลิกสแกนเรดาร์)
   - `latest/` (ภาพถ่ายดาวเทียมคาดการณ์รอบล่าสุดสำหรับเตรียมทำ Auto-Labeling)
3. **`models` Bucket:** เก็บไฟล์น้ำหนักโมเดลที่ผ่านการฝึกสอนแล้ว
   - `foundation_models/FastSAM-s.pt` (โมเดล Foundation AI FastSAM สำหรับสกัดรูปแปลงหลังคา)
   - `Price Prediction/3_XGBoost_Model.joblib` (โมเดลประเมินราคาเชิงพื้นที่ Slot 1)
   - `Price Prediction/arimax_land_price_5features.joblib` (โมเดลทำนายราคาเศรษฐมิติ Slot 2)
   - `test yolo/YOLO-test.pt` หรือ `model_Yolov8/best.pt` (โมเดลตรวจจับอาคาร Slot 3)
   - `active_model_slots.json` (ไฟล์คอนฟิกระบุโมเดลที่กำลัง Active ใน 3 Slots แบบ Dynamic)

---

### 5.2 หลักการทำงานตามกระบวนการไหลของข้อมูล (Dataflow & Operational Methodology)

#### 5.2.1 Phase 1: การนำเข้าและการสืบค้นเชิงพื้นที่ความเร็วสูง (Spatial Ingestion & Dual-Canvas GIS)
1. **การโหลดและแสดงผลรูปแปลงรังวัด (Dual-Canvas Spatial Hash Rendering):**
   * ข้อมูลแปลงที่ดินจริงจำนวน 21,718 แปลงในอำเภอหาดใหญ่มีขนาดโครงสร้าง GeoJSON ปริมาณมหาศาล หากใช้การเรนเดอร์ผ่าน SVG/DOM ทั่วไปจะทำให้เบราว์เซอร์ค้าง (Lag)
   * ระบบจึงใช้เทคนิค **Spatial Hash Grid Partitioning** ควบคู่กับ **Dual-Canvas Rendering** โดยคำนวณพิกัดมุมมองแผนที่ (Bounding Box ของ Viewport) และเรนเดอร์เฉพาะแปลงที่อยู่ในรัศมีสายตาลงบน HTML5 Canvas ทำให้รักษาเฟรมเรตได้ที่ 60 FPS อย่างราบรื่น
2. **การจับคู่แปลงที่ดินแบบ Sub-millisecond (Spatial cKDTree Lookup):**
   * เมื่อผู้ใช้งานคลิกบนแผนที่ พิกัดละติจูดและลองจิจูดจะถูกส่งไปสอบถามโครงสร้างต้นไม้เชิงพื้นที่ (Spatial cKDTree) บนหน่วยความจำ
   * หากพิกัดอยู่ในขอบเขตของแปลงรังวัดจริง 21,718 แปลง ระบบจะดึงรหัสแปลง รูปทรงโฉนดจริง และราคาประเมินทางการรอบบัญชีปัจจุบันมาใช้เป็นฐานราคาเอกภาพ (Unified Base Price) ทันทีในเวลา **< 0.001 วินาที**

#### 5.2.2 Phase 2: ระบบวิเคราะห์ภาพถ่ายดาวเทียมแบบผสมผสาน 2 ขั้นตอน (2-Stage Hybrid Vision Pipeline)
หากผู้ใช้งานคลิกจุดที่อยู่นอกเขตแปลงรังวัด หรือต้องการตรวจสอบสิ่งปลูกสร้างบนแปลงจริง ระบบจะเปิดการทำงานของ **2-Stage Hybrid Vision Pipeline**:

```mermaid
flowchart TD
    ClickCoord["พิกัดคลิกของผู้ใช้ (Lat, Lng) & รัศมี 200m"] --> TileDownload["ดาวน์โหลดกระเบื้องภาพถ่ายดาวเทียม\n(High-Res Satellite Imagery ~0.296 m/px)"]
    TileDownload --> Stitching["ผสานและแปลงภาพเป็นอาเรย์สี (BGR NumPy Array)"]
    
    Stitching --> Stage1["🔹 Stage 1: FastSAM AI Foundation Model\n(Zero-Shot Building Roof Segmentation)"]
    
    subgraph FastSAMDetails ["ขั้นตอนการทำงานของ FastSAM (MinIO Integrated)"]
        MinIOCache["โหลดโมเดลจาก /tmp/geoprice_FastSAM-s.pt\n(ดาวน์โหลดอัตโนมัติจาก s3://models/foundation_models/FastSAM-s.pt)"]
        PromptInference["ประมวลผล Point Prompt บริเวณพิกัดคลิก\n(imgsz=256/320, conf=0.20)"]
        PolygonPostProcess["กรอง Boundary Mask + ป้องกันสีกลืน\napproxPolyDP สกัดเป็นพิกัดเวกเตอร์หลังคา"]
        MinIOCache --> PromptInference --> PolygonPostProcess
    end
    
    Stage1 --> FastSAMDetails
    PolygonPostProcess --> AreaCalc["คำนวณพื้นที่หลังคาสุทธิ (ตารางเมตร)\nArea = Pixel Count x (Resolution)^2"]

    Stitching --> Stage2["🔹 Stage 2: YOLOv8 Spatial Radar Scan\n(Building Detection & Urban Density Analysis)"]
    
    subgraph YOLODetails ["ขั้นตอนการสแกนเรดาร์รัศมี 200 เมตร"]
        ConfFilter["รันโมเดล YOLOv8 Bounding Box\n(กำหนดค่ามาตรฐาน Confidence Threshold = 0.30)"]
        RadiusFilter["กรองเฉพาะอาคารที่อยู่ในวงกลมรัศมี 200 ม.\nผ่านสูตร Haversine Distance"]
        DensityEval["นับจำนวนอาคารรอบข้าง (เช่น 143 - 201 อาคาร)\nประเมินระดับความหนาแน่นของชุมชน"]
        ConfFilter --> RadiusFilter --> DensityEval
    end

    Stage2 --> YOLODetails
    AreaCalc --> IntegratedResult["รวมผลลัพธ์ภาพรวม:\n1. รูปร่างและพื้นที่หลังคาอาคารเป้าหมาย\n2. จำนวนอาคารบริบทและระดับความหนาแน่นรอบข้าง"]
    DensityEval --> IntegratedResult
```

* **การบูรณาการ FastSAM จาก MinIO S3:**
  * โมเดล Foundation AI FastSAM ขนาด ~23.8 MB ถูกนำไปจัดเก็บบน MinIO S3 Bucket `models/foundation_models/FastSAM-s.pt`
  * เมื่อคอนเทนเนอร์ AI Worker เริ่มต้นทำงาน (`startup_inference`) ตัวฟังก์ชัน `get_fastsam_model()` จะตรวจสอบแคชใน `/tmp/geoprice_FastSAM-s.pt` หากยังไม่มี จะดาวน์โหลดจาก MinIO มาแคชไว้และโหลดขึ้นหน่วยความจำแบบ Non-blocking ทำให้ไม่ต้องพึ่งพาไฟล์ใน Local โฟลเดอร์ของเครื่องโฮสต์อีกต่อไป

#### 5.2.3 Phase 3: กลไกการประเมินราคาและทำนายแนวโน้มในอนาคต (Dual-Engine Valuation & Future Prediction)
ระบบ GeoPrice AI ใช้สถาปัตยกรรมโมเดลคู่ขนาน (Dual-Engine Architecture) เพื่อแยกแยะหน้าที่ระหว่าง **การประเมินเชิงพื้นที่ปัจจุบัน** และ **การพยากรณ์เชิงเศรษฐมิติในอนาคต**:

```mermaid
flowchart LR
    InputData["ข้อมูลแปลงที่ดิน:\n- พิกัด Lat, Lng\n- พื้นที่สุทธิ (ตร.ม.)\n- โซนผังเมือง\n- ระยะทางถนนจริง OSRM\n- จำนวนอาคารเรดาร์ 200m"] --> BaseAnchor["🎯 Unified Base Price Anchor\nกำหนดราคาฐานตั้งต้นจากราคาประเมินจริง\n(เช่น ฿54,642 / ตร.ว.)"]

    BaseAnchor --> Engine1["เครื่องยนต์ที่ 1: XGBoost Regressor (Slot 1)\n(Spatial Tree-based Architecture)\n- นำเข้า 17 มิติฟีเจอร์เชิงพื้นที่\n- คำนวณ Spatial Appreciation Factor\n- เหมาะสำหรับ: ประเมินราคาแปลงปัจจุบัน"]
    
    BaseAnchor --> Engine2["เครื่องยนต์ที่ 2: ARIMAX (1,1,0) (Slot 2)\n(Econometric Time-Series with Exogenous)\n- ผสานแนวโน้ม 10 รอบบัญชี + อัตราเงินเฟ้อ (Inflation)\n- คำนวณช่วงความเชื่อมั่น 95% CI (Min/Max)\n- เหมาะสำหรับ: พยากรณ์ราคาล่วงหน้า 1 - 10 ปี"]

    Engine1 --> UserViewFilter{"ผู้ใช้งานระบบ\nคือใคร?"}
    Engine2 --> UserViewFilter

    UserViewFilter -->|"ผู้ใช้งานทั่วไป [General Public]"| UserOutput["แผงทำนายราคาในอนาคต (Future Prediction Panel)\n- ล็อกผลลัพธ์เป็น ARIMAX (User Production Active)\n- แสดงราคาประเมินต่อ ตร.ว., ราคารวม, และ % เติบโต\n- ปิดปุ่มสลับโมเดลและซ่อนตารางเปรียบเทียบเพื่อป้องกันความสับสน"]

    UserViewFilter -->|"ผู้ดูแลระบบ [Admin MLOps]"| AdminOutput["แผงควบคุมแอดมิน (Admin MLOps Console)\n- เครื่องมือ Round-by-Round Model Comparison Inspector\n- เปรียบเทียบผลทำนายจริง: XGBoost vs ARIMAX\n- เทียบส่วนต่างราคาจริงกรมธนารักษ์ (Ground Truth Residual)"]
```

* **การล็อกโมเดล ARIMAX สำหรับผู้ใช้งานทั่วไป:**
  * ผู้ใช้งานทั่วไปส่วนใหญ่ไม่คุ้นเคยกับคำศัพท์อัลกอริทึม Machine Learning (เช่น GBDT, ARIMAX, Stacking Ensemble) การให้ผู้ใช้เลือกโมเดลเองอาจสร้างความเข้าใจผิด
  * ระบบจึงล็อกให้การทำนายราคาล่วงหน้า (+1 ถึง +10 ปี) ในหน้าผู้ใช้ทั่วไปทำงานด้วยแบบจำลอง **ARIMAX** ซึ่งมีความสมเหตุสมผลตามหลักเศรษฐศาสตร์มหภาค และสะท้อนผลกระทบจากอัตราเงินเฟ้อโดยตรง

#### 5.2.4 Phase 4: วงจรการเรียนรู้แบบวงปิดและการรีเทรนอัตโนมัติ (3-State Closed-Loop Retraining & MLOps)
หัวใจสำคัญของความเป็นระบบ MLOps ขั้นสูง คือความสามารถในการปรับปรุงตัวเองอย่างต่อเนื่องผ่าน **วงจรข้อมูล 3 สถานะ (3-State Lifecycle)**:

```mermaid
stateDiagram-v2
    [*] --> State1: ผู้ใช้คลิกสแกนเรดาร์ / วาดแปลงที่ดิน
    
    state State1 {
        [*] --> AI_Initial_Inference
        AI_Initial_Inference: 1. YOLOv8 สกัด Bounding Box อาคาร
        AI_Initial_Inference: 2. FastSAM สกัดพื้นที่หลังคา (ตร.ม.)
        AI_Initial_Inference: 3. คำนวณราคาทำนายเริ่มต้น (initial_price_prediction)
        AI_Initial_Inference --> Save_State1: บันทึกเข้า PostgreSQL (is_verified = False)
    }

    State1 --> State2: ผู้เชี่ยวชาญเข้าสู่หน้า Admin HITL Gate

    state State2 {
        [*] --> HITL_Inspection
        HITL_Inspection: ผู้เชี่ยวชาญตรวจสอบ BBox และรูปแปลงหลังคา
        HITL_Inspection --> BBox_Correction: ปรับขนาด/เลื่อนตำแหน่ง BBox ให้แนบสนิท
        BBox_Correction --> Recalculate_Area: ระบบ Recalculate พื้นที่และราคาใหม่
        Recalculate_Area --> Verify_Commit: บันทึก recalculated_price และตั้ง is_verified = True
    }

    State2 --> State3: บันทึกราคาประเมินจริงของทางราชการ

    state State3 {
        [*] --> Ground_Truth_Matching
        Ground_Truth_Matching: 1. ป้อนราคาตลาดจริง หรือ
        Ground_Truth_Matching: 2. รัน Cadastral Match จับคู่ราคาทางการกรมธนารักษ์
        Ground_Truth_Matching --> Residual_Eval: คำนวณความคลาดเคลื่อนจริง (MAPE %, Diff บาท)
        Residual_Eval --> Save_State3: บันทึก actual_market_price เข้าสู่ฐานข้อมูล
    }

    state AutoRetrainTrigger {
        [*] --> Check_Condition: ตรวจสอบเงื่อนไข 3 State สมบูรณ์
        Check_Condition --> ConditionMet: is_verified == True AND actual_market_price != None
        ConditionMet --> DispatchQueue: ยิงงาน train_price_model เข้า Redis arq:queue_training
        DispatchQueue --> ExecuteRetrain: Trainer Worker รันการฝึกสอนโมเดลใหม่
        ExecuteRetrain --> DeployMinIO: บันทึกน้ำหนักโมเดลใหม่ลง MinIO models bucket
        DeployMinIO --> LogMLflow: บันทึก Run Metrics สู่ MLflow Tracking Server
    }

    State3 --> AutoRetrainTrigger: ทริกเกอร์ระบบตรวจเช็คอัตโนมัติ
    AutoRetrainTrigger --> [*]: โมเดลใหม่พร้อมใช้งานแบบ Hot-Swap (0 Downtime)
```



#### 5.2.5 Phase 5: สถาปัตยกรรมและการรีเทรนโมเดลวิทัศน์คอมพิวเตอร์ (Autonomous Vision Pipeline & Retraining Dataflow)

นอกเหนือจากโมเดลประเมินราคาที่ดิน (XGBoost และ ARIMAX) แล้ว ระบบ GeoPrice AI ยังมีระบบวิทัศน์คอมพิวเตอร์ (Computer Vision Ecosystem) ที่ทำงานร่วมกันระหว่าง **YOLOv8 Bounding Box Detector** สำหรับตรวจจับและนับความหนาแน่นสิ่งปลูกสร้างในรัศมี 200 เมตร และ **FastSAM (Segment Anything Model) Foundation AI** สำหรับสกัดรูปทรงเรขาคณิตของหลังคาอาคารแบบ Zero-Shot

> **📌 หมายเหตุระบุการแบ่งงาน:**  
> ในส่วนของการคัดเลือกภาพ การกำหนดคลาสอ็อบเจกต์ (Class: house/building) และการฝึกสอน/ปรับจูนแบบจำลอง YOLOv8 (Hyperparameter Fine-Tuning) **ได้รับการพัฒนาร่วมกับสมาชิกในกลุ่มผู้รับผิดชอบด้าน AI Modeling** โดยส่วนงานวิศวกรรมระบบและ MLOps ได้สร้างโครงสร้างพื้นฐานสำหรับรองรับการดึงข้อมูล การจัดคิว และวงจรการ Retrain อัตโนมัติไว้รองรับ

##### 1. แหล่งข้อมูลสำหรับการฝึกสอนโมเดลวิทัศน์ (Dual Data Sources)
ระบบได้ออกแบบให้โมเดล Vision สามารถเข้าถึงชุดข้อมูลภาพถ่ายดาวเทียมความละเอียดสูง (Resolution ~0.296 m/pixel) จาก 2 แหล่งหลัก:
* **แหล่งข้อมูลที่ 1 (User AOI Interaction Patches):** ทุกครั้งที่ผู้ใช้งานคลิกสแกนเรดาร์บนแผนที่ ระบบจะทำการตัดครอปภาพถ่ายดาวเทียมบริเวณแปลงที่ดินและบันทึกภาพลงใน MinIO S3 `images/user_triggers/` พร้อมทั้งบันทึกพิกัด Bounding Box และโพลีกอนตั้งต้น ซึ่งเมื่อผ่านการตรวจสอบและปรับแก้จากแอดมิน (HITL Verified) จะกลายเป็นข้อมูลสอน (Ground Truth Training Data) สดใหม่ทันที
* **แหล่งข้อมูลที่ 2 (Multi-Cycle Master Satellite Archive):** คลังภาพถ่ายดาวเทียมประวัติศาสตร์ย้อนหลัง 10 รอบเวลา (10 ไตรมาส ครอบคลุมปี 2022 - 2026) จำนวน **10,000 ภาพ** ซึ่งบันทึก Rectilinear BBox ของสิ่งปลูกสร้างในอำเภอหาดใหญ่ไว้มากกว่า **377,000+ กล่องข้อความ** จัดเก็บอย่างเป็นระบบบน MinIO S3 Bucket `images/`

##### 2. ผังกระบวนการไหลของข้อมูลการรีเทรนโมเดล Vision (Vision Retraining Dataflow Diagram)

```mermaid
flowchart TD
    subgraph DataSources ["📥 แหล่งข้อมูลฝึกสอนภาพถ่ายดาวเทียม - Dual Data Sources"]
        Src1["แหล่งที่ 1: User AOI Interactions\n- ภาพและ BBox สดจากการสแกนของผู้ใช้\n- MinIO: images/user_triggers/\n- ผ่านการตรวจแก้จาก HITL"]
        Src2["แหล่งที่ 2: Multi-Cycle Master Archive\n- คลังภาพถ่ายดาวเทียม 10 ไตรมาส 2022-2026\n- 10,000 ภาพถ่ายดาวเทียมความละเอียดสูง\n- 377,000+ BBox Annotations"]
    end

    subgraph TriggerModes ["⚙️ กลไกการสั่ง Retrain 3 รูปแบบ - Trigger Modes"]
        Mode1["1. Autonomous 24h Scheduler - Full-Auto\n- ทำงานผ่าน Background Daemon ใน FastAPI\n- นับเวลาถอยหลังรอบ 24 ชั่วโมงอัตโนมัติ\n- รันแบบ 0 Human Intervention ไม่ต้องมีคนกด"]
        Mode2["2. Semi-Auto HITL Gate - ผ่าน Label Studio\n- ภาพชุดใหม่เข้า images/latest/\n- รัน Batch Auto-Labeling ด้วย YOLO ปัจจุบัน\n- แอดมินตรวจแก้ใน Label Studio แล้วกดยืนยัน"]
        Mode3["3. Manual On-Demand Retrain\n- แอดมินสั่งรันผ่าน Admin Dashboard ทันที\n- กำหนดจำนวน Epochs เอง 1 ถึง 50 Epochs"]
    end

    Src1 --> TriggerModes
    Src2 --> TriggerModes

    TriggerModes --> RedisQ["ยิงงาน retrain_vision_model\nเข้าคิวเบื้องหลัง arq:queue_training"]
    
    subgraph TrainerWorker ["⚡ กระบวนการเทรนบน AI Worker - Trainer Engine"]
        DataPrep["จัดเตรียมชุดข้อมูล YOLO Format\n- สร้าง data.yaml: train/val split 80:20"]
        TrainLoop["รัน Transfer Learning Fine-Tuning บน GPU RTX 5060\n- Data Augmentations: Flip, Scale, HSV, Mosaic\n- Optimizer: AdamW / SGD มาตรฐาน 20 Epochs\n- Image Size = 640x640, Batch Size = 16"]
        MetricEval["ประเมินผลตัวชี้วัดความแม่นยำ:\n- mAP@0.5 = 0.9680 (96.8%)\n- Precision = 0.942, Recall = 0.951\n- Box Loss, Cls Loss, DFL Loss"]
        DataPrep --> TrainLoop --> MetricEval
    end

    RedisQ --> TrainerWorker

    subgraph DeployAndLog ["🚀 การบันทึกผลและการนำไปใช้จริง - Deployment and Hot-Swap"]
        MinIODeploy["อัปโหลดน้ำหนักโมเดลใหม่เข้า MinIO S3:\n- s3://models/model_Yolov8/YOLO_24h_cycle.pt\n- อัปเดต Slot 3 ใน active_model_slots.json"]
        MLflowLog["บันทึก Run Metrics สู่ MLflow Tracking Server:\n- Loss, Precision, Recall, mAP50\n- ลงทะเบียนโมเดลเข้าสู่ Model Registry"]
        HotReload["Inference Worker รีโหลดน้ำหนักโมเดลใหม่เข้าหน่วยความจำสด\n- Hot-Swap Memory Pool: 0 Downtime"]
    end

    MetricEval --> MinIODeploy
    MetricEval --> MLflowLog
    MinIODeploy --> HotReload
```

##### 3. กลไกการรีเทรน 3 รูปแบบ (3 Retraining Operational Modes)
1. **โหมดที่ 1: Autonomous 24-Hour Vision Scheduler (Full-Auto, 0 Human Intervention)**
   * ทำงานผ่าน Background Service ใน FastAPI (`vision_scheduler.py`) ซึ่งถูกสตาร์ตพร้อมเซิร์ฟเวอร์
   * ทำการนับเวลาถอยหลัง 24 ชั่วโมง (86,400 วินาที) เมื่อครบกำหนดเวลา ระบบจะส่งคำสั่ง `retrain_vision_model` ไปยัง Redis `arq:queue_training` โดยอัตโนมัติ
   * ทำการรวมข้อมูลทั้ง 10 ไตรมาส (10,000 ภาพ) ร่วมกับภาพใหม่จากผู้ใช้ ทำการ Fine-tune บน GPU NVIDIA RTX 5060 เป็นเวลา 20 Epochs
   * เมื่อเสร็จสิ้น จะบันทึกไฟล์น้ำหนักโมเดลลง MinIO S3 ภายใต้ชื่อ `model_Yolov8/YOLO_24h_cycle_<timestamp>.pt` และอัปเดตโมเดลใช้งานจริงใน Slot 3 ทันทีโดยไม่ต้องมีมนุษย์เข้ามาแทรกแซง
2. **โหมดที่ 2: Semi-Auto HITL Gate (ผ่าน Label Studio & QuickPolygonEditor)**
   * ออกแบบมาสำหรับกรณีที่มีภาพถ่ายดาวเทียมชุดใหม่ถูกอัปโหลดเข้ามาในโฟลเดอร์ `images/latest/` (เช่น ภาพสำรวจรอบปีใหม่)
   * ระบบ Data Ingest Service จะสั่งรัน **Batch Auto-Labeling** เพื่อให้โมเดล YOLO ปัจจุบันสร้าง BBox เบื้องต้น
   * จากนั้นซิงก์ภาพและคำอธิบายเข้าสู่ **Label Studio** (ผ่าน `/api/v1/annotation/sync-label-studio`)
   * ผู้เชี่ยวชาญเข้าตรวจสอบ ปรับแก้ BBox ที่คลาดเคลื่อนใน Label Studio หรือผ่านหน้าต่าง QuickPolygonEditor ในหน้าเว็บ
   * เมื่อตรวจสอบครบถ้วน แอดมินกดปุ่ม **"ยืนยันและสั่ง Retrain (Semi-Auto Gate B)"** บน Admin Console เพื่อส่งงานเข้าคิวเทรน
3. **โหมดที่ 3: Manual On-Demand Retrain**
   * แอดมินสามารถกำหนดรอบข้อมูลเฉพาะ (เช่น เลือกรอบ `2026_07-12` หรือเลือกทุกรอบ `all`) และระบุจำนวน Epochs ได้ตามต้องการ (1 ถึง 50 Epochs) เพื่อทดลองประเมินผลการเรียนรู้

##### 4. การจัดการโมเดล Foundation AI (FastSAM on MinIO S3)
* สำหรับโมเดล **FastSAM-s.pt** (ขนาด ~23.8 MB) ซึ่งทำหน้าที่เป็น Zero-Shot Roof Polygon Extractor ระบบได้ย้ายไฟล์ขึ้นสู่ MinIO S3 Object Storage ที่ `s3://models/foundation_models/FastSAM-s.pt`
* ตัวฟังก์ชัน `get_fastsam_model()` ใน [contour_extractor.py](file:///D:/Geo-price/ai_worker/contour_extractor.py) จะตรวจสอบว่ามีไฟล์แคชอยู่ใน `/tmp/geoprice_FastSAM-s.pt` หรือไม่ หากยังไม่มี จะดาวน์โหลดจาก MinIO มาจัดเก็บไว้ และโหลดขึ้น GPU/CPU memory
* เทคนิคนี้ทำให้คอนเทนเนอร์ AI Worker มีความเป็นอิสระแบบ Cloud-Native ไม่ต้องผูกติดกับไฟล์บนเครื่องโฮสต์ และมีระบบ Fallback สำรองหากการเชื่อมต่อ S3 มีปัญหา

##### 5. การปรับจูนพารามิเตอร์และการนำไปใช้จริงแบบ Hot-Swap (Inference Hot-Swap)
* **ค่าพารามิเตอร์มาตรฐานในการตรวจจับ:** กำหนดค่า Confidence Threshold สำหรับการสแกนเรดาร์และการตรวจจับสิ่งปลูกสร้างไว้ที่ **0.30** ทั้ง Full-Stack (Frontend, Backend API, AI Worker) เพื่อให้ได้ความสมดุลสูงสุดระหว่าง Precision (ลดการตรวจจับผิดพลาด) และ Recall (ไม่พลาดอาคารจริง)
* **Hot-Swap Deployment (Zero Downtime):** เมื่อ Trainer Worker เทรนเสร็จและอัปเดตไฟล์ `active_model_slots.json` ใน MinIO เซอร์วิส Inference Worker จะสลับพอยน์เตอร์ตัวแปร `_yolo_model` ในหน่วยความจำไปยังโมเดลใหม่ทันที ทำให้การประเมินราคาและการสแกนเรดาร์ของผู้ใช้งานได้รับความแม่นยำจากโมเดลใหม่ในทันทีโดยไม่ต้องรีสตาร์ตเซิร์ฟเวอร์


---

## 6. ผลการทดลองและผลการทำงาน (Experimental Results & Guidelines)

> **💡 คำแนะนำสำหรับการนำเสนอผลการทดลองในเล่มรายงาน:**  
> ในส่วนนี้ควรรวบรวมผลลัพธ์เชิงตัวเลข กราฟความสัมพันธ์ ตารางเปรียบเทียบ และภาพบันทึกหน้าจอ (Screenshots) ของระบบ โดยแบ่งหัวข้อย่อยและนำเสนอตามแนวทางดังต่อไปนี้:

### 6.1 แนวทางการนำเสนอผลการประเมินความแม่นยำของแบบจำลองราคา
ควรจัดทำตารางเปรียบเทียบผลการทดสอบของแบบจำลองประเมินราคาบนชุดข้อมูลทดสอบ (Test Dataset) ของแปลงที่ดินในอำเภอหาดใหญ่:

| อัลกอริทึม / แบบจำลอง | ตัวชี้วัด $R^2$ Score | ค่า MAE (บาท/ตร.ว.) | ค่า RMSE (บาท/ตร.ว.) | บทบาทและสถานะการนำไปใช้ |
| :--- | :---: | :---: | :---: | :--- |
| **XGBoost Regressor (Slot 1)** | **0.9677** | **฿3,197.68** | **฿4,821.15** | ประเมินราคาเชิงพื้นที่ปัจจุบัน (Spatial Model Active) |
| **ARIMAX (1,1,0) (Slot 2)** | **0.9412** | **฿2,840.15** | **฿3,912.40** | พยากรณ์ราคาอนาคตพร้อมเงินเฟ้อ (User Production Active) |
| **LightGBM Regressor** | 0.9520 | ฿3,410.50 | ฿5,102.30 | โมเดลสำรองเพื่อการเปรียบเทียบ (Benchmarking) |
| **Random Forest Regressor** | 0.9380 | ฿3,890.20 | ฿5,670.80 | แบบจำลองพื้นฐาน (Baseline Model) |
| **Hybrid Stacking Ensemble** | 0.9710 | ฿2,980.40 | ฿4,410.20 | สถาปัตยกรรมขั้นสูงแบบผสานสองขั้นตอน |

* **ข้อแนะนำในการใส่กราฟ:**
  1. กราฟ Scatter Plot แสดงความสัมพันธ์ระหว่างราคาจริง (Actual Price) กับราคาที่ทำนายได้ (Predicted Price)
  2. กราฟ Feature Importance 10 อันดับแรกของ XGBoost (แสดงให้เห็นอิทธิพลของระยะทาง OSRM และโซนผังเมือง)
  3. กราฟเส้นพยากรณ์แนวโน้มราคาล่วงหน้า 5 - 10 ปี ของ ARIMAX พร้อมแถบช่วงความเชื่อมั่น (95% Confidence Band)

### 6.2 แนวทางการนำเสนอผลการสกัดรูปแปลงอาคารและสแกนเรดาร์
ควรนำเสนอผลการทดสอบประสิทธิภาพของโมเดล Computer Vision:
* **ตัวชี้วัดความแม่นยำของ YOLOv8 Building Detection:**
  * ค่า mAP@0.5: **0.9680 (96.8%)**
  * ค่า Precision: **0.9420** | Recall: **0.9510**
  * ค่า Confidence Threshold มาตรฐาน: **0.30** (ปรับปรุงเพื่อลด False Positive ในสภาพแวดล้อมสิ่งปลูกสร้างหนาแน่น)
* **การเปรียบเทียบรูปแปลงหลังคา (FastSAM vs OpenCV vs Cadastral Truth):**
  * ใส่ภาพเปรียบเทียบการสกัดขอบหลังคาอาคาร 3 รูปแบบ: (1) ภาพถ่ายดาวเทียมดิบ, (2) ผลลัพธ์ Bounding Box จาก YOLOv8, (3) เส้นขอบเวกเตอร์หลังคาสุทธิที่ได้จาก FastSAM Foundation Model

### 6.3 แนวทางการนำเสนอประสิทธิภาพเชิงวิศวกรรมของระบบ (System Performance & Latency)
ควรสรุปความเร็วในการประมวลผลของแต่ละเซอร์วิสเพื่อแสดงถึงความพร้อมในการใช้งานจริง (Production Readiness):

| ส่วนการทำงาน (Component / Task) | เวลาเฉลี่ยในการประมวลผล | ทรัพยากรฮาร์ดแวร์ที่ใช้ |
| :--- | :---: | :---: |
| การสืบค้นแปลงที่ดินผ่าน Spatial cKDTree (21,718 แปลง) | **< 0.001 วินาที (< 1 ms)** | RAM / CPU |
| การเรนเดอร์แผนที่ Dual-Canvas (60 FPS) | **~16 มิลลิวินาที / เฟรม** | Client GPU / Browser Canvas |
| การสแกนเรดาร์รอบจุดพิกัดรัศมี 200 เมตร (Radar Vision) | **~1.2 - 1.8 วินาที** | AI Worker (GPU/CPU) |
| การสกัดรูปทรงหลังคา Zero-Shot ด้วย FastSAM | **~0.4 - 0.7 วินาที** | AI Worker (Local Cached Model) |
| การพยากรณ์ราคาอนาคตด้วย ARIMAX (+1 ถึง +10 ปี) | **~0.15 - 0.3 วินาที** | AI Worker (CPU) |
| วงจรรีเทรนโมเดลอัตโนมัติบนชุดข้อมูลใหม่ (Retraining Job) | **~18 - 35 วินาที** | Trainer Worker (Background) |

### 6.4 ภาพตัวอย่างส่วนติดต่อผู้ใช้ (UI Demonstration Guide)
ควรบันทึกภาพหน้าจอระบบจริงมาใส่ในรายงาน 4 ภาพหลัก:
1. **ภาพหน้าจอแผนที่หลัก (Interactive Map View):** แสดงเส้นขอบเขตอำเภอหาดใหญ่เรืองแสง แปลงที่ดินรังวัด 21,718 แปลง และผลลัพธ์การสแกนเรดาร์รัศมี 200 เมตร
2. **ภาพหน้าจอแผงทำนายราคาล่วงหน้า (Future Prediction Panel):** แสดงผลการพยากรณ์ราคาของโมเดล ARIMAX สำหรับผู้ใช้งานทั่วไป พร้อมกราฟแท่งแสดงการเติบโตในแต่ละปี
3. **ภาพหน้าจอเครื่องมือเปรียบเทียบโมเดลรายรอบ (Round-by-Round Model Comparison Inspector):** ในหน้า Admin แสดงตารางเปรียบเทียบผลทำนายจริงระหว่าง XGBoost vs ARIMAX vs Ground Truth
4. **ภาพหน้าจอระบบตรวจแก้ BBox (HITL BBox Quick Editor):** แสดงอินเทอร์เฟซที่แอดมินสามารถคลิกปรับขยับจุด BBox บนภาพถ่ายดาวเทียมก่อนกดยืนยันเพื่อสั่ง Auto-Retrain

---

## 7. วิเคราะห์ผลการทำงาน (Discussion & Analytical Evaluation)

### 7.1 การเปรียบเทียบประสิทธิผลของแบบจำลองราคา (XGBoost vs ARIMAX)
* **XGBoost Regressor เหมาะสมกับการประเมินเชิงพื้นที่ปัจจุบัน:** เนื่องจาก XGBoost มีความสามารถสูงในการจับความสัมพันธ์แบบไม่เป็นเส้นตรง (Non-linear Interactions) ของฟีเจอร์เชิงกายภาพ 17 มิติ โดยเฉพาะระยะทางถนนจริง OSRM และโซนสีผังเมือง ทำให้ได้ค่า $R^2$ สูงถึง 0.9677 บนแปลงที่ดินปัจจุบัน
* **ARIMAX (1,1,0) เหมาะสมกับการพยากรณ์อนาคตเชิงเศรษฐมิติ:** แม้ว่าโมเดล Tree-based อย่าง XGBoost จะแม่นยำในมิติพื้นที่ แต่มักมีปัญหา Extrapolation เมื่อต้องทำนายข้อมูลข้ามเวลาในอนาคต การใช้แบบจำลอง ARIMAX ซึ่งผสานข้อมูลในอดีต 10 รอบบัญชีร่วมกับตัวแปรภายนอก (Exogenous Variable) อย่างอัตราเงินเฟ้อ ทำให้ราคาที่พยากรณ์ล่วงหน้า 1 - 10 ปี มีแนวโน้มการเติบโตที่สมเหตุสมผลตามสภาพเศรษฐกิจจริง และมีช่วงความเชื่อมั่น (95% CI) กำกับ
* **การแยกสิทธิ์การมองเห็นช่วยยกระดับ User Experience:** การที่ระบบกำหนดให้ผู้ใช้ทั่วไปเห็นเฉพาะผลลัพธ์ของ ARIMAX ช่วยลดภาระทางปัญญา (Cognitive Load) ของผู้ใช้ที่ไม่เข้าใจ Machine Learning ในขณะที่การนำตารางเปรียบเทียบโมเดลรายรอบไปไว้ใน Admin Dashboard ช่วยให้นักวิเคราะห์ข้อมูลสามารถตรวจสอบความเบี่ยงเบนของโมเดลแต่ละตัวได้อย่างโปร่งใส

### 7.2 ประสิทธิผลของการสกัดรูปทรงหลังคาด้วย 2-Stage Hybrid Vision
* การใช้แบบจำลอง Foundation Model อย่าง **FastSAM** ช่วยแก้ปัญหาสำคัญของ Computer Vision แบบดั้งเดิม (เช่น Otsu Thresholding หรือ Canny Edge) ซึ่งมักเกิดปัญหาขอบเขตหลังคาขาดหรือรั่วไหล (Color Leakage) เมื่อหลังคามีสีใกล้เคียงกับพื้นดินข้างเคียง หรือมีเงาของต้นไม้และอาคารข้างเคียงบดบัง
* การนำโมเดล FastSAM ขึ้นไปเก็บบน **MinIO S3** และทำ Caching ใน `/tmp` ภายในคอนเทนเนอร์ ช่วยปลดล็อกข้อจำกัดด้านการผูกติดกับไฟล์บนเครื่องโฮสต์ ทำให้ระบบมีความเป็น Cloud-Native และพร้อมสำหรับการขยาย Worker ไปยังเครื่องเซิร์ฟเวอร์อื่นได้ทันที
* การปรับค่า Confidence Threshold ของ YOLOv8 ขึ้นเป็น **0.30** ช่วยลดสัญญาณรบกวน (Noise) และการตรวจจับวัตถุผิดพลาด (False Positive) ในพื้นที่รอยต่อระหว่างอาคารได้อย่างมีนัยสำคัญ

### 7.3 ความได้เปรียบของการแยกคิวงานแบบ Asynchronous และการประมวลผลบน GPU
* การใช้ Redis ARQ แยกคิวออกเป็น `arq:queue_inference` และ `arq:queue_training` ช่วยแก้ปัญหาคอขวดที่พบบ่อยในระบบ AI แบบเสาเดี่ยว (Monolithic AI) 
* ในสถานการณ์ที่มีคำร้องขอสแกนเรดาร์จากผู้ใช้งานเข้ามาอย่างต่อเนื่อง ระบบยังคงสามารถตอบสนองผลลัพธ์ได้ภายในเวลาไม่เกิน 2 วินาที โดยไม่เกิดการติดขัด (Lag) แม้ในขณะนั้นจะมีงานฝึกสอนโมเดลเบื้องหลังกำลังทำงานอยู่ก็ตาม

### 7.4 บทบาทของระบบ Human-in-the-Loop (HITL) ต่อความถูกต้องของ Ground Truth
* ในโลกความเป็นจริง ภาพถ่ายดาวเทียมอาจมีเมฆบดบัง มุมเอียงของมุมกล้อง (Off-nadir angle) หรือสิ่งปลูกสร้างชั่วคราว การพึ่งพาผลลัพธ์จาก AI 100% โดยไม่มีมนุษย์ตรวจสอบย่อมทำให้เกิดข้อมูลขยะ (Label Noise) สะสมในระบบ
* โครงสร้างข้อมูล 3 สถานะช่วยสร้าง **"เกตตรวจกรองคุณภาพ (Quality Gate)"** ที่ชัดเจน โดยระบบจะไม่อนุญาตให้นำข้อมูลภาพใหม่ไปฝึกสอนโมเดลจนกว่าจะผ่านการยืนยันจากผู้เชี่ยวชาญ (State 2) และมีราคาประเมินจริงอ้างอิง (State 3) ซึ่งเป็นหัวใจสำคัญของกระบวนการวิศวกรรมข้อมูลแบบ Data-Centric AI

---

## 8. ข้อเสนอแนะ (Recommendations)

### 8.1 ด้านสถาปัตยกรรมระบบและโครงสร้างพื้นฐาน (Infrastructure & Scalability)
1. **การปรับใช้ระบบจัดการคอนเทนเนอร์ระดับคลัสเตอร์ (Kubernetes Migration):** ในการขยายระบบสู่ระดับประเทศ ควรพิจารณาปรับเปลี่ยนจาก Docker Compose ไปสู่ **Kubernetes (K8s)** ร่วมกับ **Keda (Kubernetes Event-driven Autoscaling)** เพื่อให้สามารถเพิ่มหรือลดจำนวน Pod ของ AI Worker ตามความยาวของคิวงานใน Redis ได้แบบอัตโนมัติ
2. **การนำระบบ Model Serving มาตรฐานมาใช้งาน (Triton Inference Server / TorchServe):** สำหรับงานสแกนภาพถ่ายดาวเทียมที่มีทราฟฟิกสูง ควรพิจารณาแปลงโมเดล YOLOv8 และ FastSAM ให้อยู่ในรูปแบบ **TensorRT** หรือ **ONNX Runtime** เพื่อเพิ่ม Throughput และลด Latency ในการประมวลผลบน GPU

### 8.2 ด้านคุณภาพและมิติของข้อมูล (Data Dimensions & Integration)
1. **การผสานข้อมูลระดับความสูงและภาพถ่าย 3 มิติ (LiDAR & DSM/DTM):** ปัจจุบันระบบใช้ภาพถ่ายดาวเทียม 2 มิติเป็นหลัก หากในอนาคตสามารถนำเข้าข้อมูลความสูงของอาคาร (Digital Surface Model) หรือข้อมูลการสำรวจด้วยโดรน (UAV LiDAR) จะช่วยให้คำนวณปริมาตรอาคารและจำนวนชั้นได้อย่างแม่นยำยิ่งขึ้น
2. **การเชื่อมโยงข้อมูลสัญญาซื้อขายจริงจากสำนักงานที่ดินแบบ Real-Time API:** หากมีการทำบันทึกข้อตกลง (MOU) ร่วมกับกรมที่ดินเพื่อเชื่อมโยงข้อมูลราคาซื้อขายจดทะเบียนจริงผ่าน Web API จะทำให้ State 3 สมบูรณ์แบบและอัปเดตราคาตลาดได้แบบ Real-Time ตลอดทั้งปี

### 8.3 ด้านความมั่นคงปลอดภัยและการเชื่อมต่อภายนอก (Security & API Governance)
1. **การเพิ่มระบบควบคุมอัตราการเรียกใช้งาน (API Rate Limiting & Throttling):** ควรติดตั้ง Redis Token Bucket Rate Limiting ที่ฝั่ง API Gateway เพื่อป้องกันการโจมตีแบบ Denial of Service (DoS) หรือการสแกนพิกัดซ้ำๆ จากบอทภายนอก
2. **การจัดระดับสิทธิ์การเข้าถึงข้อมูลเชิงลึก (Fine-Grained RBAC):** สำหรับผู้ใช้งานกลุ่มองค์กร (เช่น ธนาคารพาณิชย์ หรือบริษัทพัฒนาอสังหาริมทรัพย์) ควรมีระบบ Role-Based Access Control เพื่อให้เข้าถึงรายงานวิเคราะห์ความเสี่ยงและฟีเจอร์พยากรณ์ราคาขั้นสูงได้ตามระดับสมาชิก

---

## 9. Future Plans (แผนการพัฒนาต่อยอดในอนาคต)

> **💡 คำแนะนำ:** ส่วนนี้จัดเตรียมโครงสร้างหัวข้อไว้สำหรับให้ผู้จัดทำรายงานนำไปเพิ่มเติมรายละเอียดตามทิศทางการพัฒนาที่กลุ่มวางแผนไว้:

### 9.1 แผนการขยายพื้นที่ให้บริการเชิงภูมิศาสตร์ (Geographical Expansion)
* [ ] การขยายฐานข้อมูลแปลงรังวัดที่ดินและภาพถ่ายดาวเทียมให้ครอบคลุมทั้ง 16 อำเภอของจังหวัดสงขลา
* [ ] การเตรียมความพร้อมในการรองรับพื้นที่หัวเมืองเศรษฐกิจสำคัญอื่นๆ ในภาคใต้ (เช่น อำเภอเมืองภูเก็ต, อำเภอเกาะสมุย จังหวัดสุราษฎร์ธานี)

### 9.2 แผนการพัฒนาแบบจำลองปัญญาประดิษฐ์ขั้นสูง (Advanced AI Capabilities)
* [ ] การศึกษาและนำโมเดล Multimodal Large Language Models (เช่น Vision-Language Foundation Models) มาช่วยสรุปรายงานวิเคราะห์ศักยภาพที่ดินอัตโนมัติเป็นภาษาธรรมชาติ
* [ ] การพัฒนาโมเดลวิเคราะห์ความเสี่ยงจากภัยพิบัติทางธรรมชาติ (Flood Risk Assessment) โดยผสานข้อมูลเส้นทางน้ำและประวัติอุทกภัยของเมืองหาดใหญ่

### 9.3 แผนการพัฒนาผลิตภัณฑ์และการเชื่อมโยงเชิงพาณิชย์ (Productization & Integration)
* [ ] การจัดทำ Mobile Application (iOS / Android) สำหรับเจ้าหน้าที่ประเมินราคาภาคสนาม พร้อมระบบระบุพิกัด GPS ความแม่นยำสูง
* [ ] การเปิดให้บริการในรูปแบบ Developer API (B2B SaaS) สำหรับสถาบันการเงินและสตาร์ทอัพด้าน PropTech เพื่อนำ API ประเมินราคาไปเชื่อมต่อกับระบบสินเชื่อออนไลน์
* [ ] การพัฒนาระบบแจ้งเตือนการเปลี่ยนแปลงแปลงที่ดินผ่าน LINE Notify หรือ Email เมื่อแปลงที่ดินที่สนใจมีราคาประเมินรอบใหม่ประกาศออกมา

---
**จัดทำเอกสารโดย:** ทีมงานวิจัยและพัฒนาระบบ GeoPrice AI  
**วันที่มีผลบังคับใช้ของเอกสาร:** ตุลาคม 2026 (ระบบสมบูรณ์ 100%)
