Welcome to the rock-paper-sissiors wiki!

import random

options = ['가위', '바위' ,'보']
user = input("가위, 바위, 보 중 선택하세요: ")
computer = random.choice(options)

print(f"당신: {user} / 컴퓨터: {computer}")

if user == computer:
    print("무승부입니다!")
elif (user == "가위" and computer == "보") or /
     (user ==  "바위" and computer == "가위") or /
     (user == "보" and computer == "바위"):
    print("이겼습니다!")
eles:
    print("졌습니다!")