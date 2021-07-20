Welcome to the ThaiNationalIDCard wiki!

หากในอนาคตต้องการแก้ไขเพื่ออ่านข้อมูลใน Chip เพิ่มให้แก้ไขที่
1. IAPDU_THAILAND_IDCARD.cs เพิ่ม Property ใหม่เข้าไป
2. APDU_THAILAND_IDCARD.cs การเพิ่ม Field ในไฟล์นี้ทำได้โดยเพิ่ม Property ใหม่เข้าไป
จากที่ลองแกะดูการกำหนด Offset ของข้อมูลจะอยู่ Array ตำแหน่งที่ 3 และ 4 เช่น ถ้า เราต้องการให้อ่านข้อมูบที่ Offset ที่ 4 ให้กำหนด Array ตัวที่ 3 เป็น 0x00 และ ตัวที่ 4 เป็น 0x04 (เป็นค่า Hexadecimal ที่มีค่าไม่เกิน 255 หรือ 0xff) ในกรณีที่ตำแหน่ง Offset เกินกว่า 255 เช่น Offset ที่ 5657 ถ้า convert Decimal เป็น Hexadecimal จะได้ค่าเท่ากับ 1619 ในกรณีนี้เราจะกำหนด Array ตัวที่ 3 = 0x16 และ ตัวที่ 4 = 0x19 ส่วนความยาวของข้อมูลจะอยู่ Array ตำแหน่งที่ 7

        public byte[] EF_CHIPNO
        {
            //เลขรหัสกำกับใต้รูป
            //Offset 5657= HEX 1619 = 0x16, 0x19
            get
            {
                return new byte[] { 0x80, 0xb0, 0x16, 0x19, 0x02, 0x00, 0x0e }; 
            }
            set { }
        }

ที่เหลือน่าจะแกะกันต่อได้นะครับ