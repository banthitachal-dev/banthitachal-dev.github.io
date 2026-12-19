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

**Output:** e146847ece1962adcf2bf2ef6f68b8e9a8c97195ea7d43f93b5cfe5df4240d58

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

**Output:** 1ca7f1c3af0962e22f6ee306359e87ef7276f5ef4c626e80abdc9aa888a61d07

## ภาพแคปหน้าจอ

![My Integrity Checking](intrgrity.png)


