
cat > "$HOME/save_quranic_adam_study.sh" <<'SCRIPT'
#!/data/data/com.termux/files/usr/bin/bash
set -Eeuo pipefail

REPO="$HOME/Wadaian-Ila-Allah-Bidhnihi-Wa-Sirajan-Munira"
DIR="$REPO/milyar/quran_research"
FILE="$DIR/quranic_study_adam_caliphate_bloodshed_hidden_truth_and_iblis.md"

echo "=== دراسة آدم والخلافة وكشف المكتوم ==="

if [ ! -d "$REPO/.git" ]; then
    echo "خطأ: المستودع غير موجود: $REPO"
    exit 1
fi

cd "$REPO"

BRANCH="$(git branch --show-current)"
if [ "$BRANCH" != "main" ]; then
    echo "خطأ: الفرع الحالي هو $BRANCH وليس main"
    exit 1
fi

if [ -e "$FILE" ]; then
    echo "توقف: الملف موجود مسبقاً ولن يتم استبداله."
    echo "$FILE"
    exit 1
fi

if ! command -v termux-clipboard-get >/dev/null 2>&1; then
    echo "يرجى تثبيت Termux:API وتثبيت تطبيق Termux:API."
    exit 1
fi

CONTENT="$(termux-clipboard-get)"

if [ -z "$CONTENT" ]; then
    echo "الحافظة فارغة. انسخ نص الدراسة كاملاً ثم أعد التشغيل."
    exit 1
fi

mkdir -p "$DIR"
printf '%s\n' "$CONTENT" > "$FILE"

echo "تم إنشاء الملف:"
echo "$FILE"

git add "$FILE"

git commit -m "Add Quranic study on Adam caliphate bloodshed and hidden truth"

echo "=== محاولة الرفع إلى GitHub ==="
git push origin main

echo "=== انتهى الأمر ==="
echo "تحقق من رابط المستودع للتأكد من ظهور الملف."
SCRIPT

chmod +x "$HOME/save_quranic_adam_study.sh"
bash "$HOME/save_quranic_adam_study.sh"
