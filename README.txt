HOSPITAL MANAGEMENT SYSTEM — শিক্ষার্থী প্রজেক্ট

ফাইল:
- index.html: সম্পূর্ণ ওয়েব অ্যাপ (HTML + CSS + JavaScript)

চালানো:
1. ZIP Extract করুন।
2. index.html Chrome/Edge/Firefox-এ খুলুন।
3. রোগী ও ডাক্তার যোগ করুন।
4. অ্যাপয়েন্টমেন্ট এবং বিলিং মেনু ব্যবহার করুন।

ফিচার:
- Dashboard ও পরিসংখ্যান
- Patient Add / Edit / Delete / Search
- Doctor Add / Edit / Delete / Search
- Appointment তৈরি, সম্পন্ন বা বাতিল
- Billing, Paid/Unpaid অবস্থা
- CSV Export
- LocalStorage-এ ডেটা সংরক্ষণ
- মোবাইল ও কম্পিউটার উপযোগী responsive design

GitHub Pages-এ চালানো:
1. GitHub-এ নতুন Public repository তৈরি করুন, যেমন hospital-management-system
2. এই ZIP Extract করে index.html এবং README.txt ফাইল repository-তে Upload files দিয়ে আপলোড করুন।
3. Commit changes চাপুন।
4. Repository > Settings > Pages এ যান।
5. Build and deployment অংশে Deploy from a branch নির্বাচন করুন।
6. Branch: main এবং folder: /(root) নির্বাচন করে Save করুন।
7. কিছুক্ষণ পর Pages অংশে দেওয়া URL খুললেই ওয়েবসাইট চলবে।

গুরুত্বপূর্ণ সীমাবদ্ধতা:
এটি front-end demo; কোনো server/database login নেই। তথ্য ওই browser-এর LocalStorage-এ থাকে। অন্য ডিভাইসে একই তথ্য দেখা যাবে না এবং browser data মুছলে রেকর্ড হারাতে পারে।
বাস্তব হাসপাতালের রোগীর সংবেদনশীল তথ্য এই demo-তে সংরক্ষণ করবেন না। বাস্তব ব্যবহারের জন্য নিরাপদ backend, authentication, access control, encryption, backup ও আইনগত/গোপনীয়তা যাচাই প্রয়োজন।
