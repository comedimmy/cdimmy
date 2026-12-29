# Slide 1：封面（約 15 秒）

Hello everyone. | Today, I will share this paper about sports Tech, | called AI Coach. | It is from ACM Multimedia 2019.

中文意思：大家早安。今天我要分享一篇叫 AI Coach 的論文，來自 2019 ACM 多媒體研討會。我是吳易軒，謝謝大家。
小提醒：AI Coach 跟 Wu 放慢一點唸清楚就好。
# Slide 2：大綱（約 15 秒）

So, this is the outline. | First, I will introduce the problem. | Next, I will explain the methods. | Then, I will show the results. | Finally, I will share the conclusion.

中文意思：我們先看大綱。第一，我會介紹問題；接著說明方法；然後展示結果；最後分享結論。
小提醒：這幾句就是講義裡的 signposting，照著 First / Next / Then / Finally 走，聽眾會很跟得上。
# Slide 3：前言（約 30 秒）

First, why do we need an AI coach? | A real professional coach may be expensive | and hard to meet anytime. | Many sports apps also do not give personal advice. | So, this paper builds an AI system | to help people train better.

中文意思：第一，為什麼需要 AI 教練？真人教練可能很貴，也很難隨時見到。很多運動 App 也給不出個人化建議。所以這篇論文做了一個 AI 系統，幫大家練得更好。
小提醒：personal 唸清楚，不用硬裝腔調。
# Slide 4：方法（約 45 秒）

Next, let's look at the methods. | First, the system finds body points | from sports videos. | This is called human pose estimation. | Second, it checks how the body moves | over time. | Then, it gives simple tips | to fix wrong actions. | It also uses real tests, | like ski jump videos.

中文意思：接著看方法。第一，系統會從運動影片找出身體關節點，這叫人體姿態估計。第二，它會檢查身體隨時間的移動方式。然後給出簡單建議，修正錯誤動作。它也用了真實測試，例如跳台滑雪影片。
小提醒：human pose estimation 算專有名詞，唸完停半秒再接下一句。
# Slide 5：結果比較（約 40 秒）

As you can see in Figure 3, | this slide shows the results of AI Coach. | It was tested on 63 ski jump videos. | The system can mark bad poses, | like bent hips or crossed boards. | It also shows a score and example clips. | However, two good poses were marked as errors, | so pose estimation still has limits.

中文意思：現在比較結果。真人教練花費很高，平常不容易用。一般 App 便宜，但回饋比較弱。AI 教練比較好用，也能給更好的個人化幫助。
小提醒：對照表格時，講到哪一欄就指一下或看一眼螢幕，不用整張表全唸。
# Slide 6：討論與結論（約 30 秒）

To conclude, this slide shows three takeaways and gaps. | First, it improves accessibility | and helps people learn sports in a smart way. | It has also been validated, | but it still needs more tests in real life. | So, future work should expand to more sports | and handle camera occlusion.

中文意思：總結來說，AI 教練能用聰明的方式幫人學運動。它在真實生活中還需要更多測試，不過已經展現出運動 AI 很好的未來。
小提醒：still needs more tests 保留一點語氣，符合學術報告不把話說滿的習慣。
# Slide 7：結尾（約 5 秒）

That is all for my presentation. | Thanks.

中文意思：我的報告到這裡，謝謝。

有人問如果鏡頭被擋住 或是衣服太寬鬆怎麼辦
That is a good question. | Right now, blocked views are a hard problem. | The model may miss some body points. | So, the system needs a clear camera view.

有人問數據是多少
This is a short demo paper, | so it does not report accuracy scores.

有人問能不能取代真人教練
No, I don't think it can fully replace a real coach. | It is good for basic practice at home. | For hard skills or safety, | a real coach is still better.

有人問能不能應用在其他運動種類
Yes, it can be used for other sports. | In this paper, they tested it on ski jumps. | But it still needs new videos | to train for different sports.
