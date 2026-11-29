# Risk (Information Security)

## นิยามตาม [CISSP Student Glossary](https://www.isc2.org/certifications/cissp/cissp-student-glossary)

- The likelihood that a threat will exploit a vulnerability to cause harm to an asset, combined with the magnitude of the resulting impact.

## นิยามตาม [NIST Glossary](https://csrc.nist.gov/glossary/term/risk)

- A measure of the extent to which an entity is threatened by a potential circumstance or event, and typically a function of: (i) the adverse impacts that would arise if the circumstance or event occurs; and (ii) the likelihood of occurrence.
- In information security, the potential for an unwanted outcome resulting from an incident, event, or occurrence, as determined by its likelihood and the associated consequences.

---

## แปลไทย

### Gemini

- โอกาสที่ภัยคุกคาม (Threat) จะเข้ามาใช้ประโยชน์จากช่องโหว่ (Vulnerability) เพื่อสร้างความเสียหายให้กับทรัพย์สินทางสารสนเทศ โดยพิจารณาร่วมกับระดับความรุนแรงของผลกระทบที่เกิดขึ้น
- มาตรวัดระดับที่ระบบหรือองค์กรถูกคุกคามจากเหตุการณ์ที่อาจเกิดขึ้น ซึ่งโดยทั่วไปจะประเมินจาก 2 ปัจจัยหลัก คือ (1) ผลกระทบในทางลบที่จะเกิดขึ้นหากเหตุการณ์นั้นเกิดจริง และ (2) ความน่าจะเป็นที่จะเกิดเหตุการณ์นั้น
- ในด้านความมั่นคงปลอดภัยสารสนเทศ หมายถึงโอกาสที่จะเกิดผลลัพธ์อันไม่พึงประสงค์จากเหตุการณ์หรือภัยคุกคามด้านความปลอดภัย โดยพิจารณาจากโอกาสในการเกิดและผลกระทบที่ตามมา

### ChatGPT

- ความน่าจะเป็นที่ภัยคุกคามจะเจาะผ่านช่องโหว่เพื่อสร้างความเสียหายต่อทรัพย์สินขององค์กร เมื่อนำมาประเมินร่วมกับขนาดของความเสียหายที่อาจเกิดขึ้น
- ตัวชี้วัดระดับความเสี่ยงที่องค์กรหรือระบบกำลังเผชิญจากเหตุการณ์ที่ไม่พึงประสงค์ โดยคำนวณจาก 2 องค์ประกอบ คือ (1) ความเสียหายที่จะเกิดหากเหตุการณ์นั้นเกิดขึ้นจริง และ (2) โอกาสในการเกิดเหตุการณ์ดังกล่าว
- ในบริบทของความปลอดภัยสารสนเทศ คือความเป็นไปได้ที่จะเกิดผลลัพธ์เชิงลบจากเหตุการณ์ด้านความปลอดภัย ซึ่งประเมินจากโอกาสในการเกิดและผลกระทบที่ตามมา

---

## ตัวอย่างในโลกความเป็นจริง

- **ในชีวิตประจำวัน (การเชื่อมต่อ Public Wi-Fi โดยไม่ระวัง):** การใช้ Wi-Fi สาธารณะตามร้านกาแฟหรือสนามบินเพื่อทำธุรกรรมทางการเงิน มีความเสี่ยงด้านความปลอดภัย (Security Risk) สูง เนื่องจากผู้ไม่หวังดีอาจดักจับข้อมูลผ่านการโจมตีแบบ Man-in-the-Middle (MitM) เพื่อขโมยรหัสผ่านหรือข้อมูลบัตรเครดิตได้
- **ในชีวิตการทำงาน (การเปิดพอร์ตฐานข้อมูลทิ้งไว้และใช้รหัสผ่านอ่อน):** การที่นักพัฒนาเปิดพอร์ตของ MySQL หรือ Docker ไว้ให้เข้าถึงได้จากภายนอกโดยไม่ตั้ง Firewall และใช้รหัสผ่านที่เดาง่าย ถือเป็นความเสี่ยงร้ายแรงที่แฮกเกอร์จะใช้ช่องโหว่นี้เข้ามาเจาะระบบ ขโมยข้อมูลลูกค้า หรือฝัง Ransomware จนทำให้ระบบของบริษัทล่มและเสียหายหนัก
