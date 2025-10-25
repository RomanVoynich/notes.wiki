1. Install Sublime Text 4 Build 4200
2. create file _anyfile_ in your home directory

```bash
cd "/Applications/Sublime Text.app/Contents/MacOS/" || exit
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

codesign --force --deep --sign - "/Applications/Sublime Text.app"
``` 
2. make _anyfile_ executable            
```
chmod a+x _anyfile_
```
3. execute it
4. required **Xcode command line Tools**
5. insert key
```
----- BEGIN LICENSE ----- 
TwitterInc 
200 User License 
EA7E-890007 
1D77F72E 390CDD93 4DCBA022 FAF60790 
61AA12C0 A37081C5 D0316412 4584D136 
94D7F7D4 95BC8C1C 527DA828 560BB037 
D1EDDD8C AE7B379F 50C9D69D B35179EF 
2FE898C4 8E4277A8 555CE714 E1FB0E43 
D5D52613 C3D12E98 BC49967F 7652EED2 
9D2D2E61 67610860 6D338B72 5CF95C69 
E36B85CC 84991F19 7575D828 470A92AB 
------ END LICENSE ------
```

[source](https://gist.github.com/maboloshi/feaa63c35f4c2baab24c9aaf9b3f4e47?permalink_comment_id=5496870#gistcomment-5496870)