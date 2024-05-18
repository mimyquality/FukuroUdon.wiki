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

### ActiveRelay to GameObject

- Event Type ： 連動させたい条件
  - Active And Inactive ： オブジェクトがアクティブになった時と非アクティブになった時
  - Active ： オブジェクトがアクティブになった時のみ
  - Inactive ： オブジェクトが非アクティブになった時のみ
- GameObjects ： この配列にセットしたゲームオブジェクトは、このゲームオブジェクトがアクティブになった時にアクティブに、非アクティブになった時に非アクティブになります
- Invert ： 動作を反転します(このオブジェクトがアクティブになった時に配列のゲームオブジェクトを非アクティブに、非アクティブになった時にアクティブにします)

### ActiveRelay to Component

- Event Type ： 連動させたい条件
  - Active And Inactive ： オブジェクトがアクティブになった時と非アクティブになった時
  - Active ： オブジェクトがアクティブになった時のみ
  - Inactive ： オブジェクトが非アクティブになった時のみ
- Components ： この配列にセットしたコンポーネントのうち下表にあるものは、このオブジェクトのアクティブ(activeInHierarchy)が反転した時に表記の動作をします。Udonの制約により汎用化が難しかったため需要の高そうなもののみ。表記にないコンポーネントは要望があれば追加実装します。  
  - *** Collider ： オブジェクトがアクティブになった時にコンポーネントを有効に、非アクティブになった時に無効にします
  - *** Renderer ： オブジェクトがアクティブになった時にコンポーネントを有効に、非アクティブになった時に無効にします
  - Occlusion Portal ： オブジェクトがアクティブになった時に *Open* を **無効** に、非アクティブになった時に **有効** にします
  - *** Constraint ： オブジェクトがアクティブになった時にコンポーネントを有効に、非アクティブになった時に無効にします
- Invert ： 動作を反転します(このオブジェクトがアクティブになった時に配列のコンポーネントを無効に、非アクティブになった時に有効にします)

### ActiveRelay to Animator

- Event Type ： 連動させたい条件
  - Active ： オブジェクトがアクティブになった時のみ
  - Inactive ： オブジェクトが非アクティブになった時のみ
  - Active And Inactive ： オブジェクトがアクティブになった時と非アクティブになった時
- Animator ： パラメーターをセットするAnimator
- Trigger Name ： 指定した名前のTrigger型にtrueをセットします
- Bool Name ： 指定した名前のBool型に *Bool Value* の値をセットします
- Int Name ： 指定した名前のInt型に *Int Value* の値をセットします
- Float Name ： 指定した名前のFloat型に *Float Value* の値をセットします

### ActiveRelay to Effect

- Invert ： *Emit For \*\*\** が0の時の動作を反転します
- Audio Source For Active ： *Sound For Active* に登録された音声の再生先
- Sound For Active ： オブジェクトがアクティブになった時に再生される音声ファイル
- Particle For Active ： *Emit For Active* によるパーティクル放出の実行先
- Emit For Active ： オブジェクトがアクティブになった時に放出するパーティクルの数。0の時はEmissionモジュールを有効にします
- Audio Source For Inactive ： *Sound For Inactive* に登録された音声の再生先
- Sound For Inactive ： オブジェクトが非アクティブになった時に再生される音声ファイル
- Particle For Inactive ： *Emit For Inactive* によるパーティクル放出の実行先
- Emit For Inactive ： オブジェクトが非アクティブになった時に放出するパーティクルの数。0の時はEmissionモジュールを無効にします

### ActiveRelay to UdonBehaviour

- Udon Behaviour For Active ： オブジェクトがアクティブになった時に、配列にあるUdon Behaviour全てに対し *SendCustomEvent( Custom Event Name For Active )* を実行します
- Udon Behaviour For Inactive ： オブジェクトが非アクティブになった時に、配列にあるUdon Behaviour全てに対し *SendCustomEvent( Custom Event Name For Inactive )* を実行します

### ActiveRelay to VRCComponent

- Event Type ： 連動させたい条件
  - Active And Inactive ： オブジェクトがアクティブになった時と非アクティブになった時
  - Active ： オブジェクトがアクティブになった時のみ
  - Inactive ： オブジェクトが非アクティブになった時のみ
- Avatar Pedestals ： 配列にある `VRC Avatar Pedestal` 全てに対し、オブジェクトがアクティブになった時に *ChangeAvatarOnUse* を有効に、非アクティブになった時に無効にします
- Pickups ： 配列にある `VRC Pickup` 全てに対し、オブジェクトがアクティブになった時に *pickupable* を有効に、非アクティブになった時に無効にします
- Stations ： 配列にある `VRC Station` 全てに対し、オブジェクトがアクティブになった時に *disableStationExit* を有効に、非アクティブになった時に無効にします
- Invert ： 動作を反転します

### ActiveRelay to ObjectSync

- Event Type ： 連動させたい条件
  - Active And Inactive ： オブジェクトがアクティブになった時と非アクティブになった時
  - Active ： オブジェクトがアクティブになった時のみ
  - Inactive ： オブジェクトが非アクティブになった時のみ
- VRC Object Syncs ： この配列にセットした `VRC Object Sync` は、このオブジェクトのアクティブ(activeInHierarchy)が反転した時に以下の動作をします
- Manual Object Syncs ： この配列にセットした `Manual Object Sync` は、このオブジェクトのアクティブ(activeInHierarchy)が反転した時に以下の動作をします
- Is Kinematic
  - NoChange ： 何もしません
  - Normal ： 配列にある全てに対し、オブジェクトがアクティブになった時に *Is Kinematic* を有効に、非アクティブになった時に無効にします。この動作は同期します
  - Invert ： 配列にある全てに対し、オブジェクトがアクティブになった時に *Is Kinematic* を無効に、非アクティブになった時に有効にします。この動作は同期します
- Use Gravity
  - NoChange ： 何もしません
  - Normal ： 配列にある全てに対し、オブジェクトがアクティブになった時に *Use Gravity* を有効に、非アクティブになった時に無効にします。この動作は同期します
  - Invert ： 配列にある全てに対し、オブジェクトがアクティブになった時に *Use Gravity* を無効に、非アクティブになった時に有効にします。この動作は同期します
- Respawn
  - NoChange ： 何もしません
  - Normal ： 配列にある全てに対し、オブジェクトがアクティブになった時に Respawn()を実行します。この動作は同期します
  - Invert ： 配列にある全てに対し、オブジェクトが非アクティブになった時に Respawn()を実行します。この動作は同期します

> [!WARNING]
> このコンポーネントは同期が絡むため、高頻度で切り替わらないよう、使い方に気を付けてください。  
