# NAR Dinex — Android APK Build (GitHub Actions)

এই প্রজেক্টে তোমার HTML অ্যাপটি `www/index.html` হিসেবে রাখা হয়েছে। Capacitor দিয়ে Android WebView অ্যাপ তৈরি হবে। APK GitHub Actions থেকে তৈরি ও ডাউনলোড করতে হবে।

## GitHub দিয়ে APK বানানোর ধাপ (মোবাইল থেকেও করা যাবে)

1. ZIP ফাইলটি ডাউনলোড করে Extract করো।
2. GitHub-এ লগইন করে **New repository** চাপো।
3. Repository name দাও: `NAR-Dinex-Android`। Public বা Private—যেকোনোটি বেছে নাও।
4. Repository তৈরি হলে **Add file → Upload files** চাপো। Extract করা ZIP-এর ভেতরের সব ফাইল ও ফোল্ডার একসাথে আপলোড করো। খেয়াল রাখবে `.github` ফোল্ডারটিও যেন আপলোড হয়।
5. **Commit changes** চাপো এবং মূল branch-এর নাম `main` রাখো।
6. Repository-র **Actions** ট্যাবে যাও। প্রথমবার GitHub workflow ব্যবহারের অনুমতি চাইলে Allow করো।
7. **Build NAR Dinex Android APK** workflow বেছে নিয়ে **Run workflow → Run workflow** চাপো।
8. Build শেষ হলে সবুজ টিক চিহ্ন আসবে। সফল workflow-তে নিচে **Artifacts** অংশে `NAR-Dinex-Android-APK` থাকবে।
9. Artifact ডাউনলোড করে ZIP Extract করো। ভেতরের `app-debug.apk` ফোনে Install করো। Android চাইলে browser/file manager থেকে **Install unknown apps** অনুমতি দিতে হবে।

## গুরুত্বপূর্ণ

- Android package ID: `com.thenargroup.nardinex`
- App name: `NAR Dinex`
- APK GitHub Actions-এ build হয়; এই ZIP নিজে APK নয়।
- মূল HTML-এ Tailwind CSS, Font Awesome, Chart.js, jsPDF এবং SheetJS CDN থেকে লোড হয়। তাই এসব লাইব্রেরি লোড ও সংশ্লিষ্ট ফিচার ব্যবহারের জন্য ইন্টারনেট সংযোগ প্রয়োজন।
- অ্যাপের ডেটা `localStorage`-এ থাকে। Android অ্যাপের ডেটা মুছে ফেললে বা অ্যাপ uninstall করলে স্থানীয় ডেটা হারাতে পারে; নিয়মিত Export/Backup ব্যবহার করো যদি অ্যাপে সেই সুবিধা থাকে।
