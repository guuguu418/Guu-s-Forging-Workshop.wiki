# 你好，這裡讓你學python

***

# 第一課，學會print
Print可以在python裡輸出文字<br>
就像…<br>
```py
Print(“hello”)
```
# 第二堂:學會變數
變數就類似代號,是可以在代碼中用的<br>
例如
```py
number = 123456
print(number)
print("或")
#---------------
print(f"{number}")


```
都可以<br>
只是有個雷點<br>
<details>
<summary>點我看雷點</summary>

如果這樣輸入:
```py
print("數字:{number}")
number = 123456
```
他會爆!!!

</details>

懂了吧?<br>

# 第三堂:輸入文字
```py
input("輸入文字!")
```
我說了,是輸入文字<br>
然後也可以搭配變數,像這樣:
```py
輸入內容 = input("輸入文字,不要輸入數字!")
```
就可以讓使用者輸入的內容換成文字
如果要使用者輸入數字,要這樣:
```py
number = int(input("輸入數字"))
```
才能.原因我放在下面的折疊頁中!
<details>
<summary>點我看原因</summary>

因為如果直接用的話<br>
軟體會覺得你輸的是文字,不是數字,就會報錯了!

</details>