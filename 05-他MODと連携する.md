# 05. 他MODと連携する

「本体MOD（MAW）」や「Farmer's Delight など任意の相手MOD」と連携する書き方です。
原則は **相手MODが無くてもアドオンがロード失敗しない** こと。

---

## 1. 依存の宣言（mods.toml）

`mods.toml` の `[[dependencies.<自分のmodId>]]` に相手を書きます。
**必須なら `mandatory=true`、任意なら `mandatory=false`。**

```toml
# 本体MODは必須依存
[[dependencies.the_four_primitives_and_weapons_addons_sample]]
    modId="the_four_primitives_and_weapons"
    mandatory=true
    versionRange="[1.0.0,)"
    ordering="AFTER"
    side="BOTH"

# Farmer's Delight は任意依存（無くても動く）
[[dependencies.the_four_primitives_and_weapons_addons_sample]]
    modId="farmersdelight"
    mandatory=false
    versionRange="[1.0.0,)"
    ordering="AFTER"
    side="BOTH"
```

> ⚠️ `[[dependencies.XXX]]` の `XXX` は **「このアドオン自身の modId」**。相手の modId ではありません。
> ⚠️ 各依存の `modId` は本体MODの `mods.toml` と同じ表記を使う（特に **Curios は `curios_api`**）。

---

## 2. 任意連携は「ロード判定 + ガード」で守る

相手MODがある時だけ動くコードは、`ModList.get().isLoaded(...)` で早期リターンします。

```java
@Mod.EventBusSubscriber(modid = MawSampleAddon.MODID)
public class FarmersDelightCompat {

    public static boolean isFDLoaded() {
        return ModList.get().isLoaded("farmersdelight");
    }

    @SubscribeEvent
    public static void onLivingDeath(LivingDeathEvent event) {
        if (!isFDLoaded()) return;            // ← FDが無ければ何もしない
        if (!(event.getSource().getEntity() instanceof Player player)) return;
        // …FDのナイフで倒したらボーナスドロップ…
    }
}
```

アイテムIDの照合は文字列で安全に:

```java
String heldId = ForgeRegistries.ITEMS.getKey(held.getItem()) != null
    ? ForgeRegistries.ITEMS.getKey(held.getItem()).toString() : "";
if (!Set.of("farmersdelight:iron_knife", /*…*/).contains(heldId)) return;
```

> **相手MODのアイテムをタイプに入れるだけ**なら Java不要。`weapon_types` の `items` に `"farmersdelight:iron_knife"` を書けば、そのMODが無いときは「そのIDが存在しないだけ」で無害です（[[03-武器タイプとステータス]] 参照）。

---

## 3. 本体MOD（MAW）の中身を呼ぶ

本体の機能（難易度・属性など）に触れる方法は2通り。

### 方式A：compileOnly で直接呼ぶ（本体は必須依存なのでこれが基本）

本体は `build.gradle` に取り込まれているので、`import` して直接呼べます。

```java
// 例：本体の現在難易度(aiLevel)を取得
int ai = the_four_primitives_and_weapons.command.CustomDifficultyCommand
             .getCurrentDifficulty().getAiLevel();
```

### 方式B：リフレクション（本体を任意依存にしたい／APIの変化に強くしたい場合）

コンパイル依存ゼロで、対象が無くても落ちません。

```java
private static int getMawAiLevel() {
    try {
        Class<?> c = Class.forName(
            "the_four_primitives_and_weapons.command.CustomDifficultyCommand");
        Object diff = c.getMethod("getCurrentDifficulty").invoke(null);
        return (int) diff.getClass().getMethod("getAiLevel").invoke(diff);
    } catch (Exception e) {
        return 0;   // 本体が無い/APIが変わった → 安全な既定値
    }
}
```

サンプルの `FarmersDelightCompat` は、この **「FDのロード判定 × 本体難易度のリフレクション取得」** を組み合わせて、
高難易度ほど討伐ボーナスが豪華になる、という連携を実装しています。

---

## 4. 属性を武器に焼き込む（本体の属性システム）

本体には火・氷・雷・魂・燐火・侵食・瘴気…などの**属性（Element）システム**があり、
属性はアイテムの **NBTタグ**で表現されます。武器クラスを属性ごとに量産せず、NBT付与で表現するのが定石です。

```java
// 本体API（compileOnly で参照できる場合）
ElementalDamageUtils.setElement(stack, ElementType.MIASMA, level);       // 単一属性
ElementalDamageUtils.setElementPair(stack, ElementType.FIRE, 2,
                                           ElementType.SOUL, 1);          // 複合（燐火など）
```

属性攻撃・弱点・ツールチップ表示は本体側の Mixin が透過的に処理します。詳しくは本体リポジトリの
`ELEMENT_SYSTEM.md` / `ELEMENTAL_DAMAGE_SYSTEM.md` を参照してください。

---

## まとめ：連携チェックリスト

- [ ] `mods.toml` に依存を宣言（任意なら `mandatory=false`）
- [ ] 任意連携は `ModList.get().isLoaded(...)` でガード
- [ ] 相手アイテムはIDを文字列で照合（`ForgeRegistries.ITEMS.getKey`）
- [ ] 本体呼び出しは compileOnly直呼び or リフレクション（`try/catch`で既定値）
- [ ] タイプに相手アイテムを入れるだけなら **Java不要**

---

[[ホーム|Home]] に戻る
