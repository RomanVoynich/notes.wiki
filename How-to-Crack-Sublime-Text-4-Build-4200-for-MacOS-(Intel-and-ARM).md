1. create file 
`cd "/Applications/Sublime Text.app/Contents/MacOS/" || exit
md5 -q sublime_text | grep -i "4AA67B38CCFCC37A2E7AF0239750F889" || exit

echo 00239DCF: 48 C7 C0 00 00 00 00 C3 | xxd -r - sublime_text
echo 00230C35: 90 90 90 90 90          | xxd -r - sublime_text
echo 00230C4D: 90 90 90 90 90          | xxd -r - sublime_text
echo 00239A96: C3                      | xxd -r - sublime_text
echo 0023B035: C3                      | xxd -r - sublime_text

echo 00EF9E24: 00 00 80 D2 C0 03 5F D6 | xxd -r - sublime_text
echo 00EF3570: 1F 20 03 D5             | xxd -r - sublime_text
echo 00EF3584: 1F 20 03 D5             | xxd -r - sublime_text
echo 00EF9B4C: C0 03 5F D6             | xxd -r - sublime_text
echo 00EFADA4: C0 03 5F D6             | xxd -r - sublime_text

codesign --force --deep --sign - "/Applications/Sublime Text.app"`