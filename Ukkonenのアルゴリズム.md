active point (active_node, active_edge, active_length)
タプル
新しい接尾辞をどこに挿入するのかを示す

remainder
明示的に挿入しなければならない接尾辞の数
‘abcaabca’ と remainder = 3　なら最後から3つ分持ってきた bca, ca, aを指す

internal node: 内部節点
根(root)と葉(leaf)を除いたノード

Observation1
挿入する必要のある最後の接尾辞が既に木にある場合
木は更新されない
active pointとremainderのみ更新される

Rule1
active_node=rootからの挿入後，active_lengthが0より大きい場合
active_nodeは変更されない 
active_lengthはデクリメント
active_edgeは右にシフト（挿入する次の接尾辞の最初の文字）

Rule2
このステップで初めてではない，内部節点か内部節点への挿入を作成する場合
1つ前のノードとこのノード間にsuffix linkを張る

Rule3
根ではないactive_nodeから挿入した場合
suffix linkをたどり，active_nodeをその指す先にする
suffix linkがなければ， active_nodeはrootにする
active_length, active_edgeは据え置き
葉の挿入も考慮に入れる
