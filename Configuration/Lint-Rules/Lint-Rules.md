There are many lint rules provided by DHP for `mcfunction` files,
which are put under the `datapack.lint.*` config section.

# 🎨 Stylistic Rules

These rules are used when you are formatting your functions to enforce a consistent style.

- 🎨 [`blockStateBracketSpacing`](blockStateBracketSpacing)
- 🎨 [`blockStateCommaSpacing`](blockStateCommaSpacing)
- 🎨 [`blockStateEqualSpacing`](blockStateEqualSpacing)
- 🎨 [`blockStateTrailingComma`](blockStateTrailingComma)
- 🎨 [`eol`](eol)
- 🎨 [`nbtArrayBracketSpacing`](nbtArrayBracketSpacing)
- 🎨 [`nbtArrayCommaSpacing`](nbtArrayCommaSpacing)
- 🎨 [`nbtArraySemicolonSpacing`](nbtArraySemicolonSpacing)
- 🎨 [`nbtArrayTrailingComma`](nbtArrayTrailingComma)
- 🎨 [`nbtByteSuffix`](nbtByteSuffix)
- 🎨 [`nbtCompoundBracketSpacing`](nbtCompoundBracketSpacing)
- 🎨 [`nbtCompoundColonSpacing`](nbtCompoundColonSpacing)
- 🎨 [`nbtCompoundCommaSpacing`](nbtCompoundCommaSpacing)
- 🎨 [`nbtCompoundTrailingComma`](nbtCompoundTrailingComma)
- 🎨 [`nbtDoubleOmitSuffix`](nbtDoubleOmitSuffix)
- 🎨 [`nbtDoubleSuffix`](nbtDoubleSuffix)
- 🎨 [`nbtFloatSuffix`](nbtFloatSuffix)
- 🎨 [`nbtListBracketSpacing`](nbtListBracketSpacing)
- 🎨 [`nbtListCommaSpacing`](nbtListCommaSpacing)
- 🎨 [`nbtListTrailingComma`](nbtListTrailingComma)
- 🎨 [`nbtLongSuffix`](nbtLongSuffix)
- 🎨 [`nbtShortSuffix`](nbtShortSuffix)
- 🎨 [`selectorBracketSpacing`](selectorBracketSpacing)
- 🎨 [`selectorCommaSpacing`](selectorCommaSpacing)
- 🎨 [`selectorEqualSpacing`](selectorEqualSpacing)
- 🎨 [`selectorTrailingComma`](selectorTrailingComma)
- 🎨 [`timeOmitTickUnit`](timeOmitTickUnit)

# ⚠️ Diagnostic Rules

These rules are used for computing diagnostics. Some violations of these rules can be fixed by Code Actions automatically.

All the values of diagnostic rules should be put in an array where the first element represents the severity and the second element represents the value.

```json
{
    "datapack.lint.<Name Of The Diagnostic Rule>": ["<Severity>", <Value>]
}
```

The severity could be one of the following values:

- `hint`: displayed as gray dash lines in VSCode.
- `information`: displayed as blue lines in VSCode.
- `warning`: displayed as yellow lines in VSCode.
- `error`: displayed as red lines in VSCode.

Alternatively, you can set the whole rule to `null` to disable it. 

```json
{
    "datapack.lint.<Name Of The Diagnostic Rule>": null
}
```

- ⚠️ [`blockStateSortKeys`](blockStateSortKeys) 🛠️
- ⚠️ [`idOmitDefaultNamespace`](idOmitDefaultNamespace) 🛠️
- ⚠️ [`nameOfNbtCompoundTagKeys`](nameOfNbtCompoundTagKeys)
- ⚠️ [`nameOfObjectives`](nameOfObjectives)
- ⚠️ [`nameOfTags`](nameOfTags)
- ⚠️ [`nameOfTeams`](nameOfTeams)
- ⚠️ [`nbtArrayLengthCheck`](nbtArrayLengthCheck)
- ⚠️ [`nbtBoolean`](nbtBoolean) 🛠️
- ⚠️ [`nbtCompoundKeyQuote`](nbtCompoundKeyQuote) 🛠️
- ⚠️ [`nbtCompoundKeyQuoteType`](nbtCompoundKeyQuoteType) 🛠️
- ⚠️ [`nbtCompoundSortKeys`](nbtCompoundSortKeys) 🛠️
- ⚠️ [`nbtListLengthCheck`](nbtListLengthCheck)
- ⚠️ [`nbtPathQuote`](nbtPathQuote) 🛠️
- ⚠️ [`nbtPathQuoteType`](nbtPathQuoteType) 🛠️
- ⚠️ [`nbtStringQuote`](nbtStringQuote) 🛠️
- ⚠️ [`nbtStringQuoteType`](nbtStringQuoteType) 🛠️
- ⚠️ [`nbtTypeCheck`](nbtTypeCheck) 🛠️
- ⚠️ [`selectorKeyQuote`](selectorKeyQuote) 🛠️
- ⚠️ [`selectorKeyQuoteType`](selectorKeyQuoteType) 🛠️
- ⚠️ [`selectorSortKeys`](selectorSortKeys) 🛠️
- ⚠️ [`strictAdvancementCheck`](strictAdvancementCheck) 🛠️
- ⚠️ [`strictAttributeCheck`](strictAttributeCheck)
- ⚠️ [`strictBlockCheck`](strictBlockCheck)
- ⚠️ [`strictBlockTagCheck`](strictBlockTagCheck) 🛠️
- ⚠️ [`strictBossbarCheck`](strictBossbarCheck)
- ⚠️ [`strictDimensionTypeCheck`](strictDimensionTypeCheck)
- ⚠️ [`strictEnchantmentCheck`](strictEnchantmentCheck)
- ⚠️ [`strictEntityTypeCheck`](strictEntityTypeCheck)
- ⚠️ [`strictEntityTypeTagCheck`](strictEntityTypeTagCheck) 🛠️
- ⚠️ [`strictFluidCheck`](strictFluidCheck)
- ⚠️ [`strictFluidTagCheck`](strictFluidTagCheck) 🛠️
- ⚠️ [`strictFunctionCheck`](strictFunctionCheck) 🛠️
- ⚠️ [`strictFunctionTagCheck`](strictFunctionTagCheck) 🛠️
- ⚠️ [`strictItemCheck`](strictItemCheck)
- ⚠️ [`strictItemTagCheck`](strictItemTagCheck) 🛠️
- ⚠️ [`strictLootTableCheck`](strictLootTableCheck) 🛠️
- ⚠️ [`strictMobEffectCheck`](strictMobEffectCheck)
- ⚠️ [`strictMotiveCheck`](strictMotiveCheck)
- ⚠️ [`strictObjectiveCheck`](strictObjectiveCheck)
- ⚠️ [`strictParticleTypeCheck`](strictParticleTypeCheck)
- ⚠️ [`strictPotionCheck`](strictPotionCheck)
- ⚠️ [`strictPredicateCheck`](strictPredicateCheck) 🛠️
- ⚠️ [`strictRecipeCheck`](strictRecipeCheck) 🛠️
- ⚠️ [`strictScoreHolderCheck`](strictScoreHolderCheck)
- ⚠️ [`strictSoundEventCheck`](strictSoundEventCheck)
- ⚠️ [`strictStorageCheck`](strictStorageCheck)
- ⚠️ [`strictTagCheck`](strictTagCheck)
- ⚠️ [`strictTeamCheck`](strictTeamCheck)
- ⚠️ [`stringQuote`](stringQuote) 🛠️
- ⚠️ [`stringQuoteType`](stringQuoteType) 🛠️
