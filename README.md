# hifuy
# Instagram Fake Server Tool

## 📝 وصف الأداة

أداة مكتوبة بلغة **Python** تعمل كخادم تجريبي (Fake Server) لإنستغرام
مع بعض الوظائف الإضافية للتجربة والتعلّم في بيئة اختبار.

⚠️ ملاحظة: الأداة مخصّصة لأغراض تعليمية فقط.

---

# ⚙️ Installation (Kali Linux)

## 1️⃣ تحديث النظام

```
sudo apt update && sudo apt upgrade -y
```

## 2️⃣ تثبيت Python و pip

```
sudo apt install python3 python3-pip -y
```

## 3️⃣ تثبيت Git

```
sudo apt install git -y
```

## 4️⃣ تثبيت virtualenv

```
sudo pip3 install virtualenv
```

## 5️⃣ الدخول إلى مجلد المشروع

```
cd hifuy
```

## 6️⃣ إنشاء بيئة افتراضية

```
python3 -m venv insta_env
```

## 7️⃣ تفعيل البيئة

```
source insta_env/bin/activate
```

## 8️⃣ تثبيت المكتبات المطلوبة

```
pip install flask
pip install requests
pip install instagrapi
```

---

# ▶️ طريقة التشغيل

```
python instagram_fake_server_with_download.py
```
