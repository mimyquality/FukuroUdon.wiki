# 概要

オブジェクトにアタッチすることで、そのオブジェクトのアクティブ切り替えに合わせて別オブジェクトのアクティブを切り替えたり、音を鳴らしたり、Animatorのパラメーターを書き換えたり、指定したコンポーネントのオンオフをしたりする汎用ギミック集です。  
オブジェクトのアクティブをオンオフするスイッチギミックと併用することで、スクリプトを書かずに痒いところに手が届くギミックが組めるようになります。

## 導入手順

[[Installation|Installation]]

## パッケージ内容

- ActiveRelayToGameObject
- ActiveRelayToComponent
- ActiveRelayToAnimator
- ActiveRelayToEffect
- ActiveRelayToUdonBehaviour

## 使い方

ActiveRelayを付けたいオブジェクトをHierarchyから選択し、「Add Comppnent」から `ActiveRelayTo` と検索して、使いたいコンポーネントを選んでアタッチしてください。  
*Packages > Fukuro Udon > Samples > ActiveRelay* フォルダーから使いたいPrefabをHierarchyに置く方法でもOKです。  
選んだコンポーネントに応じて、オブジェクトのアクティブ切り替えに合わせて実行される効果が違います。  

![activerelayaddcomponent](https://user-images.githubusercontent.com/86596687/196491486-3720587a-243e-4e73-8d65-d80ba13d4ce8.png)

### Active Relay To GameObject

- Event Type ： 連動させたい条件
  - Active And Inactive ： オブジェクトがアクティブになった時と非アクティブになった時
  - Active ： オブジェクトがアクティブになった時のみ
  - Inactive ： オブジェクトが非アクティブになった時のみ
- GameObjects ： この配列にセットしたゲームオブジェクトは、このゲームオブジェクトがアクティブになった時にアクティブに、非アクティブになった時に非アクティブになります。  
- Invert ： 動作を反転します(このオブジェクトがアクティブになった時に配列のゲームオブジェクトを非アクティブに、非アクティブになった時にアクティブにします)

### Active Relay To Component

- Components ： この配列にセットしたコンポーネントのうち下表にあるものは、このオブジェクトのアクティブ(activeInHierarchy)が反転した時に表記の動作をします。Udonの制約により汎用化が難しかったため需要の高そうなもののみ。表記にないコンポーネントは要望があれば追加実装します。  
  - GameObject ： オブジェクトがアクティブになった時にオブジェクトをアクティブに、非アクティブになった時に非アクティブにします
  - *** Collider ： オブジェクトがアクティブになった時にコンポーネントを有効に、非アクティブになった時に無効にします
  - *** Renderer ： オブジェクトがアクティブになった時にコンポーネントを有効に、非アクティブになった時に無効にします
  - Occlusion Portal ： オブジェクトがアクティブになった時に *Open* を **無効** に、非アクティブになった時に **有効** にします
  - *** Constraint ： オブジェクトがアクティブになった時にコンポーネントを有効に、非アクティブになった時に無効にします
- Invert ： 動作を反転します(このオブジェクトがアクティブになった時に配列のコンポーネントを無効に、非アクティブになった時に有効にします)

### Active Relay To Animator

- Event Type ： 連動させたい条件
  - Active ： オブジェクトがアクティブになった時のみ
  - Inactive ： オブジェクトが非アクティブになった時のみ
  - Active And Inactive ： オブジェクトがアクティブになった時と非アクティブになった時
- Animator ： パラメーターをセットするAnimator
- Trigger Name ： 指定した名前のTrigger型にtrueをセットします
- Bool Name ： 指定した名前のBool型に *Bool Value* の値をセットします
- Int Name ： 指定した名前のInt型に *Int Value* の値をセットします
- Float Name ： 指定した名前のFloat型に *Float Value* の値をセットします

### Active Relay To Effect

- Invert ： *Emit For \*\*\** が0の時の動作を反転します
- Audio Source For Active ： *Sound For Active* に登録された音声の再生先
- Sound For Active ： オブジェクトがアクティブになった時に再生される音声ファイル
- Particle For Active ： *Emit For Active* によるパーティクル放出の実行先
- Emit For Active ： オブジェクトがアクティブになった時に放出するパーティクルの数。0の時はEmissionモジュールを有効にします
- Audio Source For Inactive ： *Sound For Inactive* に登録された音声の再生先
- Sound For Inactive ： オブジェクトが非アクティブになった時に再生される音声ファイル
- Particle For Inactive ： *Emit For Inactive* によるパーティクル放出の実行先
- Emit For Inactive ： オブジェクトが非アクティブになった時に放出するパーティクルの数。0の時はEmissionモジュールを無効にします

### Active Relay To Udon Behaviour

- Udon Behaviour For Active ： オブジェクトがアクティブになった時に配列にあるUdon Behaviour全てに対し *SendCustomEvent( Custom Event Name For Active )* を実行します
- Udon Behaviour For Inactive ： オブジェクトが非アクティブになった時に配列にあるUdon Behaviour全てに対し *SendCustomEvent( Custom Event Name For Inactive )* を実行します
