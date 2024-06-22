# 命名規則
## 変数
### 通常変数
　　キャメルケースで書く事(camelCase)  
`int camelCase;`
### 参照型の変数
　　頭にr_を付けるキャメルケース(r_camelCase)
`int& r_camelCase`
### ポインタ型
　　頭にp_を付けるキャメルケース(p_camelCase)
`int* p_camelCase`
### ミュータブル
　　頭にmut_を付けるキャメルケース(mut_camelCase)
## 関数
　パスカルケース(PascalCase)
public void PascalCase(){}
## 引数
### 通常
　　キャメルケース(camelCase)
### 変更可能の参照型
　　頭にout_を付けたキャメルケース(out_camelCase)
### 読み取り専用の参照型
　　頭にin_を付けたキャメルケース(in_camelCase)

## クラス
　クラスはパスカルケース(PascalCase)
　構造体の場合は頭にSを付けたパスカルケース(S_PascalCase)
### メンバ変数
　　頭にm_を付けたキャメルケース(m_camelCase)
### メンバ関数
　　頭にM_を付けたパスカルケース(M_PascalCase)
## 名前空間
　パスカルケース(PascalCase)
## enum
### 外の名称
　　頭にE_を付けたパスカルケース(E_PascalCese)
### 中の名称　
　　パスカルケース(PascalCase)
　　ただしenumを作るときはenum classで作る事
## 定数
　全部大文字のスネークケース(SNALE_CASE)