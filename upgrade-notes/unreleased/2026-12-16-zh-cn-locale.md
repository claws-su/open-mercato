## zh-CN joins the shipped locale set

The platform now ships `zh-cn` dictionaries alongside `en`, `pl`, `es`, `de` and `ko`. `Locale` gains a `'zh-cn'` member, `getSupportedLocales()` returns it last, and the language switcher offers it wherever the served set is not narrowed.

**Action for downstream apps.** An exhaustive `Record<Locale, …>` that was complete before gains one member and must add `'zh-cn'`, or it stops compiling. Narrowing through `restrictLocales` / `OM_INTEGRATION_RESTRICT_LOCALES` keeps working unchanged, and no locale is removed.

The new dictionaries ship with the English value for every key; that debt is recorded in `scripts/i18n-baseline.json` and can be translated incrementally with `yarn i18n:check-values --locale zh-cn`.