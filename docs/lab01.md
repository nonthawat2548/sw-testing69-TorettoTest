# นักสืบ Software Failure

ระบบที่เลือก เหตุการณ์ Y2K – คอมพิวเตอร์สับสนปี 2000 กับปี 1900 (ปี 1999–2000)

## 1 เกิดอะไรขึ้น

ปัญหา Y2K เกิดจากข้อจำกัดด้านฮาร์ดแวร์ในทศวรรษ 1970–1980 ที่หน่วยความจำมีราคาสูงถึงระดับ 10–100 ดอลลาร์สหรัฐต่อกิโลไบต์ ทำให้นักพัฒนาออกแบบโครงสร้างข้อมูลโดยบันทึกปี ค.ศ. เพียง 2 หลักท้ายเพื่อประหยัดพื้นที่ (เช่น 1985 เก็บเป็น "85") ส่งผลให้เมื่อเวลาเปลี่ยนผ่านจากวันที่ 31 ธันวาคม 1999 เป็น 1 มกราคม 2000 ระบบจึงประมวลผลค่าปี "00" เป็นปี ค.ศ. 1900
ถึงแม้มาตรการแก้ไขเชิงป้องกันทั่วโลกจะช่วยสกัดกั้นความล้มเหลวในวงกว้างของระบบการเงินและสาธารณูปโภคไว้ได้ แต่ยังคงพบเหตุการณ์ล้มเหลวในระบบเฉพาะทางช่วงต้นปี 2000 เช่น ความผิดพลาดของระบบคำนวณอายุมารดาที่โรงพยาบาล Sheffield (สหราชอาณาจักร) และข้อผิดพลาดของอุปกรณ์ตรวจวัดรังสี ณ โรงไฟฟ้านิวเคลียร์ Shika (ประเทศญี่ปุ่น)

**แหล่งอ้างอิง** 
U.S. Senate (1999), The Guardian (2001) และ MOFA Japan (2000)

## 2 ผลกระทบ

- **ผู้เดือดร้อน** หน่วยงานรัฐและภาคเอกชนที่ใช้ระบบเก่าซึ่งเก็บปี 2 หลัก ต้องใช้เวลาและเงินตรวจแก้ระบบก่อนถึงปี 2000 ซึ่งรวมถึงโรงพยาบาล ธุรกิจขนาดเล็ก และหน่วยงานท้องถิ่นที่ถูกมองว่าเสี่ยง
- **ความเสียหายในสหรัฐ** กระทรวงพาณิชย์สหรัฐ (พ.ย. 1999) ประเมินว่าค่าใช้จ่ายตรวจแก้ Y2K ตั้งแต่ปี 1995 ถึง 2001 รวมราว 100,000 ล้านดอลลาร์สหรัฐ หรือราว 365 ดอลลาร์ต่อคน
- **ความเสียหายทั่วโลก** ประมาณการของนักวิเคราะห์ต่างกันมาก เช่น IDC ราว 300,000 ล้านดอลลาร์สหรัฐ และ Gartner ราว 600,000 ล้านดอลลาร์สหรัฐ
- **ผลจริงหลังขึ้นปี 2000** คณะกรรมการ Y2K ของวุฒิสภาสหรัฐ (ก.พ. 2000) สรุปว่ามีปัญหาเกิดขึ้นบ้างแต่ส่วนใหญ่แก้ได้เร็ว และไม่มีเหตุใดทำให้ระบบหยุดชะงักร้ายแรง ส่วน CBS News รายงานว่าคณะกรรมการระบุปัญหามากกว่า 250 รายการในราว 75 ประเทศ

แหล่งอ้างอิง Commerce (1999), Computerworld (1999), US Senate (2000) และ CBS News (2000)

## 3 Error, Defect และ Failure

- **Error** (ความผิดพลาดของคน) ผู้ออกแบบและโปรแกรมเมอร์เลือกเก็บปีเพียง 2 หลัก เช่น 99 เพื่อประหยัดหน่วยความจำ โดยไม่ได้คิดถึงกรณีที่ระบบจะยังใช้งานต่อเมื่อข้ามศตวรรษ
- **Defect** (ข้อบกพร่องในงาน) โครงสร้างข้อมูลวันที่ที่เก็บปี 2 หลัก และโค้ดที่เปรียบเทียบ เรียงลำดับ หรือคำนวณวันที่ โดยสมมติว่าปีทุกค่าอยู่ในศตวรรษ 1900
- **Failure** (อาการที่ผู้ใช้เห็น) เมื่อปีเปลี่ยนจาก 99 เป็น 00 ระบบที่มี Defect นี้อาจตีความเป็นปี 1900 ทำให้คำนวณอายุ ผลต่างของวัน หรือวันหมดอายุผิด และเรียงข้อมูลตามวันที่ผิดลำดับ

ข้อสังเกตของกลุ่มคือ Defect นี้แฝงอยู่ในระบบมานานโดยไม่เกิด Failure เพราะต้องมีเงื่อนไขกระตุ้น คือวันที่ข้ามจากปี 1999 เป็น 2000 และ Defect ที่ถูกแก้ก่อนถึงวันนั้นก็ไม่กลายเป็น Failure

แหล่งอ้างอิง US Senate (1999)

## 4. หลุดจากขั้นไหนของ V-Model

ข้อบกพร่องของ Y2K หลุดจากฝั่งซ้ายของ V-Model จำนวน 3 ขั้น

- **System Requirement** การกำหนดความต้องการของระบบไม่ได้ครอบคลุมการประมวลผลวันที่ข้ามศตวรรษอย่างเพียงพอ
- **High Level Design** การออกแบบโครงสร้างการจัดเก็บข้อมูลปี ค.ศ. เพียง 2 หลักเพื่อประหยัดพื้นที่ ทำให้ระบบไม่สามารถแยกปี 1900 และ 2000 ได้อย่างชัดเจน
- **Low Level Design** การออกแบบตรรกะและอัลกอริทึมเกี่ยวกับวันที่ไม่รองรับการเปลี่ยนค่าปีจาก 99 เป็น 00 อย่างถูกต้อง จึงอาจทำให้การคำนวณและเปรียบเทียบวันที่เกิดความผิดพลาด
หากมีการทบทวนข้อกำหนดและการออกแบบระบบอย่างรอบคอบ ปัญหาดังกล่าวอาจได้รับการตรวจพบก่อนนำระบบไปใช้งานจริง
แหล่งอ้างอิง NIST (1998) และ GAO (1998)

## 5. การทดสอบระดับใดควรจับได้

- **Unit Testing** ทดสอบฟังก์ชันประมวลผลวันที่ โดยคำนวณผลต่างระหว่างวันที่ 31 ธันวาคม 1999 และวันที่ 1 มกราคม 2000 ซึ่งผลที่ถูกต้องต้องเท่ากับ 1 วัน
- **Integration Testing** ทดสอบการรับส่งข้อมูลวันที่ระหว่างโปรแกรมและฐานข้อมูล เพื่อให้มั่นใจว่าข้อมูลปี 2000 ไม่ถูกตีความเป็นปี 1900
- **System Testing** จำลองการเปลี่ยนปีจาก 1999 เป็น 2000 ในสภาพแวดล้อมทดสอบ เพื่อประเมินการทำงานของระบบโดยรวม เช่น การคำนวณอายุ วันหมดอายุ และการจัดเรียงข้อมูลตามวันที่

 กลุ่มเห็นว่า Unit Testing เป็นระดับที่ควรตรวจพบข้อบกพร่องได้ตั้งแต่ระยะแรก โดยใช้เทคนิคการทดสอบค่าขอบเขต (Boundary Value Analysis)

แหล่งอ้างอิง GAO (1998)

## แหล่งอ้างอิง

- National Institute of Standards and Technology (NIST). (1998). Daley Says NIST to Help Small Manufacturers Avoid 'Millennium Bug'. https://www.nist.gov/news-events/news/1998/05/daley-says-nist-help-small-manufacturers-avoid-millennium-bug
- United States General Accounting Office (GAO). (1998). Year 2000 Computing Crisis: A Testing Guide. https://www.gao.gov/assets/aimd-10.1.21.pdf
- U.S. Department of Commerce, Economics and Statistics Administration. (1999). The Economics of Y2K and the Impact on the United States. https://www.commerce.gov/data-and-reports/reports/1999/11/economics-y2k-and-impact-united-states
- Computerworld. (1999). Y2K cost estimates (ประมาณการค่าใช้จ่ายทั่วโลกของ IDC และ Gartner). https://www.computerworld.com/?p=1372100
- United States Senate Special Committee on the Year 2000 Technology Problem. (1999). Investigating the Impact of the Year 2000 Problem. https://www.govinfo.gov/content/pkg/GPO-CPRT-106sprt10/pdf/GPO-CPRT-106sprt10-6.pdf
- United States Senate Special Committee on the Year 2000 Technology Problem. (2000). Y2K Aftermath - Crisis Averted: Final Committee Report. https://www.govinfo.gov/content/pkg/GOVPUB-Y1_3-PURL-LPS90964/pdf/GOVPUB-Y1_3-PURL-LPS90964.pdf
- CBS News. (2000). Y2K bug's last gasp. https://www.cbsnews.com/news/y2k-bugs-last-gasp
- - U.S. Senate Special Committee on the Year 2000 Technology Problem. (1999). *Investigating the Impact of the Year 2000 Problem* (S. Prt. 106-10). https://www.govinfo.gov/content/pkg/GPO-CPRT-106sprt10/pdf/GPO-CPRT-106sprt10.pdf
- Wainwright, M. (2001, September 14). *NHS faces huge damages bill after millennium bug error*. The Guardian. https://www.theguardian.com/uk/2001/sep/14/martinwainwright
- Ministry of Foreign Affairs of Japan. (2000, January 1). *Y2K Situation in Japan Update*. https://www.mofa.go.jp/y2k/kinfo_00028.html

## การใช้ AI

กลุ่มใช้ AI เป็นเครื่องมือสนับสนุนการค้นคว้าแหล่งข้อมูล การอธิบายแนวคิดทาง Software Testing การวิเคราะห์กรณีศึกษา Y2K และการเรียบเรียงเนื้อหาให้สอดคล้องกับวัตถุประสงค์ของงาน รวมถึงเสนอแนวทางการวิเคราะห์และเรียบเรียงเนื้อหาในหัวข้อ 4 ถึง 5