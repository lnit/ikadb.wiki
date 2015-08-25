## モデル

### Weapon
* name : string
* price : int
* メインウェポン : belong
* サブウェポン : belong
* スペシャルウェポン : belong

### MainWeapon
* weapon_type : int
  * shooter
  * blaster
  * charger
  * roller
* 第1項目
  * range : int
* 第2項目
  * attack (シューター) : int 
  * damage (ブラスター) : int 
  * charge (チャージャー) : int
  * speed (ローラー) : int
* 第3項目
  * rapid (シューター・ブラスター) : int
  * mobility (チャージャー) : int
  * weight (ローラー) : int
* real_damage : float
* max_damage : float

----
* メインウェポンの性能
  * シューター
    * 射程
    * 火力
    * 連射力
  * ブラスター
    * 射程
    * 爆発力
    * 連射力
  * チャージャー
    * 射程
    * 溜め速度
    * 機動性
  * ローラー
    * 射程
    * 塗り進み速度
    * 軽さ

### SubWeapon
* name : string

### SpecialWeapon
* name : string