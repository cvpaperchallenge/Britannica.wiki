# 概要

[XCCVグループでは研究メンバーの募集を定期的に行なっています。](https://xpaperchallenge.org/cv/xccv)
このページではXCCVの研究メンバーの募集を開始し、SNSで宣伝を行うまでの手順を説明します。

# 事前準備

応募の開始日と終了日をXCCVグループのGL (福原・片岡) と相談の上で決定して下さい。

# 手順

## 応募フォームの有効化

XCCVグループの研究メンバーへの応募は以下のGoogle Formへの解答を通じて行います。
研究メンバーの応募期間外ではGoogle Formは「回答を受け付けない」ように設定がされているため、「回答を受け付ける」ように設定を更新する必要があります。
この節ではGoogle Formの設定を更新して、回答を受け付けるようにする手順を説明します。

- [xccv応募フォーム (編集用)](https://docs.google.com/forms/d/1b3P9gM9Eo012tGuo_7cSLBp51izehj-0iTuPKIR8xq0/edit)

> **NOTE**:
> 応募フォームの編集権限はHQメンバーと一部のXCCVの運営メンバーが持っています。新しく応募フォームの編集権限が必要な場合はHQメンバーに連絡して下さい。

以下の手順に従ってGoogle Formの設定を更新して下さい。

- 上記の「xccv応募フォーム」にアクセスします。
- 「回答」(英語版では「Responses」) タブをクリックします (画像中の①)。
- 「回答を受け付けていません」(英語版では「Not accepting responses」) トグルボタンをクリックし (画像中の②)、「回答を受付中」(英語版では「Accepting responses」) になったことを確認します。

<img width="768" alt="Screen Shot 2023-01-01 at 17 19 24" src="https://user-images.githubusercontent.com/21344007/210165031-67fe066a-903d-4744-a7f7-b09792cff86e.png">

これでGoogle Formの設定が更新された筈です。以下のリンクにアクセスしてフォームへの回答が可能になっていることを確認して下さい。

- [xccv応募フォーム (回答用)](https://docs.google.com/forms/d/e/1FAIpQLSdQTiBHUeJ3mKMgNkpQ2Z1Jdj5iJ7K5_L6dSgBK_MXSDJ5frg/viewform?usp=sf_link)

> **NOTE**:
> 応募フォームは次の節で説明するように新規回答があった際にSlack通知を行うための[Google Apps Script (GAS)](https://developers.google.com/apps-script)が紐づいています。従って新しいフォームを作成して応募を開始することはしないで下さい。

## 応募フォーム回答時のSlack通知の有効化 (オプション)

> **NOTE**:
> この節で説明されている内容は既に行われており、何もしなくても大丈夫なはずです。しかし、もしかしたら今後何かの際に動作しなくなる可能性もあるため、どのように設定がされているかをこの節で説明します。次節で説明するフォームのテストの際にSlack通知が動作しなかった場合はこの節の内容を参考に設定を見直して下さい。

前の節で有効化したGoogle Formには[Google Apps Script (GAS)](https://developers.google.com/apps-script)が紐づいており、新規回答があった際にSlack通知出来るようになっています。この機能を有効化することによってFormへの新規回答への有無を確認する手間を削減することが出来ます。この節ではGASを用いたSlack通知機能の有効化の手順を説明します。

(This part is work in progress.)

## 応募フォームのテスト

この節では有効化したGoogle Formに回答があった際にSlack通知が動作するかのテストを行います。

「応募フォームの有効化」の節に記載されている「xccv応募フォーム (回答用)」のリンクからGoogle Formにテスト用の適当な回答を送信します。


回答後「応募フォームの有効化」の節に記載されている「xccv応募フォーム (編集用)」のリンクから送信した回答が確認出来れば、Google Formは正常動作しています。また、フォームの回答完了時に、下記の画像のように前節で設定したSlackチャネルに通知がされれば、Slack通知機能も正常動作しています。(2023年1月現在は「XXgrp_xccv_notification」というチャネルを通知用のチャネルとして使用しています。XXには西暦の下2桁の数字が入ります。)

## HPの情報更新 (募集開始時)

XCCVグループの研究メンバーの募集開始の情報をcvpaper.challengeのHPに反映します。
変更についてはHP担当（2022年12現在は福原）に依頼をして下さい。
行われる更新内容の例は[こちらのPull Request](https://github.com/gatheluck/cvpaperchallenge-homepage/pull/61)を参考にして下さい。

## 募集開始の宣伝

XCCVグループの研究メンバーの募集について宣伝を行います。
cvpaper.challengeのTwitterアカウント管理者（2022年12現在は片岡）に連絡をして宣伝を依頼して下さい。

## HPの情報更新 (募集終了時)

XCCVグループの研究メンバーの募集終了の情報をcvpaper.challengeのHPに反映します。
変更についてはHP担当（2022年12現在は福原）に依頼をして下さい。
行われる更新内容の例は[こちらのPull Request](https://github.com/gatheluck/cvpaperchallenge-homepage/pull/67)を参考にして下さい。