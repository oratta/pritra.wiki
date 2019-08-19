### トレーニング選択ビュー

![image](https://user-images.githubusercontent.com/622530/62588081-6c05c700-b8ff-11e9-8ab0-0b1bedb47195.png)

<pre>
【SelectTraining】
[get]
↓
trainingCard[]
　├ menu_name
　└ workoutSet[](recommend, up, down)
　　├ name
　　├ reps
　　└ set_count

【SetTrainingAPI】
[POST]{serializedWorkoutSets[]}
↓
200: O.K
</pre>

### トレーニング中ビュー

![image](https://user-images.githubusercontent.com/622530/62588114-88096880-b8ff-11e9-9e46-ab87b4623718.png)

<pre>
【NowTraining】
trainingCard[]
　├ menu_name
　└ workoutSet[](recommend, up, down)
　　├ name
　　├ reps
　　└ set_count

【Training】
[POST] serializedWorkouts[]
↓
200: o.k
</pre>

### ヒストリービュー

![image](https://user-images.githubusercontent.com/622530/62588138-9ce5fc00-b8ff-11e9-9dac-6a9d55ac0202.png)

<pre>
WIP  
【History】
[get]
↓
・取得範囲を狭めて処理を軽くする
　・直近の1ヶ月分だけ
　・選択されたものだけ
・タブが抑えたときのみ次のページを取得する
　├ 過去3ヶ月分
　├ 過去6ヶ月分
　└ 過去1年分
　※ 押すたびに取得するのではなく、リロードされるまで保持
・タブが押されたときのみ他のトレーニングを取得する

workingSet[]
　├ date
　└ level

</pre>


### アチーブメントビュー

![image](https://user-images.githubusercontent.com/622530/62592700-12a59400-b90f-11e9-9617-108af57aeea8.png)

<pre>
【Achievement】
[get]
workingSet[]
　├ max_level
　└ now_level
</pre>

### カレンダービュー(MVPではない)

![image](https://user-images.githubusercontent.com/622530/62588153-ac654500-b8ff-11e9-8321-7a30630a9579.png)
