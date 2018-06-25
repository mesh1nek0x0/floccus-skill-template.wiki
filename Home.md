Welcome to the floccus-skill-template wiki!

# What. これはなんですか？
AWS用のserverlessテンプレートの1つです。

このテンプレートを使うことで、[Slack Slash Commands](https://api.slack.com/slash-commands)の本質的な開発に集中できます。

なぜならば、このテンプレートには、必要なAWSリソース構成をserverlessで手軽構築することができ、パラメータのパースやSlackへの通知処理なども用意されたhelperクラスから実行できるからです。

具体的には以下のリソースを構築します。

*  API Gateway（Slash Commandsのエンドポイント）
* Lambda for IntentSchema（本処理へのディスパッチャー。[3秒以内のレスポンスというSlackの仕様](https://api.slack.com/slash-commands#responding_to_a_command)を満たすため）
* Lambda for Intent（本処理）
* 専用のIAM Role

ℹ️ intentSchemaとintentの概念は[Alexa Skills Kit](https://developer.amazon.com/ja/docs/ask-overviews/alexa-skills-kit-glossary.html)と同様です。

e.g. 挨拶というコマンドを用意したい場合
* intentSchema -> 挨拶コマンドとして定義し、引数に応じてどのintentを実行するか決定する
* intent -> おはよう、おやすみ、こんにちわ...etc.　intentの数だけ用意する。