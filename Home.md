______________________________________________________________________________________________________________________
WEEK 4:

git config --global user.name "your github login account"

git config --global user.email your@github.email.address

git config --global http.proxy http://proxy.mde.tw:3128

git config --global https.proxy http://proxy.mde.tw:3128

cadpb
from browser import window
content = open("2016fallcadpb_groups.txt").read()
#print(content)
result = content.splitlines()
data = ""
n = 1
for line in result:
    group = line.split(":")[1][:-1].split(",")
    #print(group)
    for i in range(len(group)):
        if i == 0:
            data +="第"+str(n)+"組組長為"+group[i]
            data += "<br /><a href='https://"+group[i]+".github.io/2016fallcadp_bg"+str(n)+"'>bg"+str(n)+"分組網頁</a><br /><br />"
        data += "組員作業網頁:<a href='https://"+ group[i]+".github.io/2016fallcadp_hw'>"+group[i]+"</a><br /><br />"
    n = n + 1
    
window.open().document.write(data)


______________________________________________________________________________________________________________________


錄影工具:

Ubuntu: kazam

Windows: ShareX

ffmpeg -i in.mp4 -vf subtitles=subtitle.srt out.mp4

1 00:00:00,000 --> 00:00:20,000 字幕內容

2 00:00:20,000 --> 00:00:29,000 字幕內容

3 00:00:29,000 --> 00:00:33,450 字幕內容

甲班 40423114 改用 g0910841123 登入 github, 分組時必須採用原學號, 但是資料處理完之後, 再利用字串取代的方式重整資料


______________________________________________________________________________________________________________________

WEEk 6



    1.2016fallcadp_hw -> gh-pages -> reveal + blog -> 2016fallcadp_agX (gh-pages, reveal + blog) -> submodule

    2.Solvespace -> part model -> assembly -> linkages

    3.OnShape -> part model -> assembly -> linkages


__________________________________________________________________________________________________________________

WEEK 8


課程評量系統: http://pygroup-ag100.rhcloud.com 
Onshape 課程資料: https://service.mde.tw:8443/downloads/onshape/OnshapeCollegeCurriculum.7z (只要在區域網路可以下載)

linkage 倉儲: https://github.com/chiamingyen/linkage (使用說明)

bitbucket: https://bitbucket.org (五人以內的免費 private repository)

git remote add (可用於多倉儲的遠端同步)

線上零件採購: http://tw.misumi-ec.com/

線性滑軌範例:https://cad.onshape.com/documents/8e3df5bad45a6a3ffc8bb28a/w/7f3e7b9b2977b1e363491ff8/e/bcf3e1a689514c62e190bcd6

鋁擠型範例:https://cad.onshape.com/documents/8e3df5bad45a6a3ffc8bb28a/w/7f3e7b9b2977b1e363491ff8/e/4ef2bc9514cb30852d2fb6b3

期中考評量內容改版期限: 2016.11.15 (星期二) 晚上 24:00 為止

Python 與 CAE: http://justinablack.com/pycalculix/

工程程式範例: http://hplgit.github.io/Programming-for-Computations/pub/p4c/p4c_Python.pdf

http://nbviewer.jupyter.org/url/flow.byu.edu/resources/PythonPrimer.ipynb

3DCAD for Python: http://www.pythonocc.org/

透過 git submodule 導入組員程式庫範例: https://scrum-1.github.io/2016fallcadp_ag100/blog/dao-ru-zu-yuan-cheng-shi-ce-shi.html

整合網站範例:http://www.robotpark.com/
