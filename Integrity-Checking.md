# Integrity Checking in Linux

## ผู้จัดทำ
- Name: Banthita Chalerm
- Topic: File Integrity Checking using SHA-256

## ขั้นตอนการทดลอง

### 1. Create a file
สร้างไฟล์ banthita.txt โดยใส่ข้อความ Hello Linux

```bash
echo "Hello Linux" > banthita.txt
```

### 2. Display file content
แสดงเนื้อหาภายในไฟล์

```bash
cat banthita.txt
```

**Output:**
```text
Hello Linux
```

### 3. Check Hash (Before Modification)
ตรวจสอบค่า SHA-256 ก่อนแก้ไขไฟล์

```bash
sha256sum banthita.txt
```

**Output:** ค่า Hash ก่อนแก้ไข (บันทึกจากหน้าจอทดลอง)

### 4. Modify the file
เพิ่มข้อความ I love cat เข้าไปในไฟล์

```bash
echo "I love cat" >> banthita.txt
```

### 5. Display content after modification
แสดงเนื้อหาหลังจากแก้ไข

```bash
cat banthita.txt
```

**Output:**
```text
Hello Linux
I love cat
```

### 6. Check Hash (After Modification)
ตรวจสอบค่า SHA-256 หลังแก้ไขไฟล์

```bash
sha256sum banthita.txt
```

**Output:** ค่า Hash หลังแก้ไข (บันทึกจากหน้าจอทดลอง)

## Conclusion

After modifying the file, the SHA-256 hash value changes. This demonstrates that SHA-256 can be used to verify file integrity and detect modifications to file content.


