https://docs.rs/combine/latest/combine/

パーサ
- combine::parser::char::digit
- combine::parser::char::letter
- combine::parser::char::spaces
- combine::parser::char::char // なんらかの文字1つ

コンビネーター
- combine::many1
- combine::sep_by
- (method)or
- (method)with
- (method)skip

文字列
combine::stream::position::Stream::new("|")
positionと一緒にState？の話が出てきているが実例はない。

パースする
<parser>.easy_parse(Stream)
Resultを返している。

streamはデータソースとのこと。
errorモジュールはエラーのカスタマイズ用。