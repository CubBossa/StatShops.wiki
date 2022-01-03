StatShops provides an abstract StatShopsExtension class.
To provide your own Currencies, DynamicPricing Values, Articles, Entry Modules or Shop Types, you can create your own class that overrides the empty methods of the StatShopsExtension class. StatShops will load all Extensions that have been registered before it was enabled. Therefore it is important that you dont forget to put StatShops on "load-before" in your plugin.yml and that you register your Extension with
```java
    StatShops.registerExtension(myExtensionInstance);

```
StatShops enables its compatibility with vault through its own instance of the StatShopsExtension class. You can check it out as a reference.
TODO link

# Register Messages
Your extension might require some messages. Since StatShops allows administrators to choose a language, you can register messages at the TranslationHandler. They will be then loaded from the language.yml. You can also provide a default message that will be written to the current language.yml if the message could not be loaded.

StatShopsExtension provides a method that you can override:
```java
	@Override
	public void registerMessages(TranslationHandler translationHandler) {
		super.registerMessages(translationHandler);

		translationHandler.registerMessages(all, the, messages, you, need);
	}
```

# Register Currencies
If you want to register a currency like gems to StatShops, you first need to create a StatShops Currency. Don't forget to also register the Article and Costs submodules!
```java
        @Override
	public void registerCurrencies(CurrencyHandler currencyHandler) {
		super.registerCurrencies(currencyHandler);

		CURRENCY_VAULT = new Currency<>(
				"money",
				StatShops.getInstance().getShopsConfig().getCurrencyVaultFormatting(),
				StatShops.getInstance().getShopsConfig().getCurrencyVaultFormattingDiscounted(),
				(integer, unused) -> Component.text(integer == 1 ? economy.currencyNameSingular() : economy.currencyNamePlural())
		) {
			@Override
			public double applyDiscount(double amount, double discount) {
				return amount * discount;
			}

			@Override
			public double getAmount(Customer customer, Void object) {
				return economy.getBalance(customer.getPlayer());
			}

			@Override
			public boolean addAmount(Customer customer, double amount, Void object) {
				return economy.depositPlayer(customer.getPlayer(), amount).transactionSuccess();
			}

			@Override
			public boolean removeAmount(Customer customer, double amount, Void object) {
				return economy.withdrawPlayer(customer.getPlayer(), amount).transactionSuccess();
			}
		};
		currencyHandler.registerCurrency(CURRENCY_VAULT);
	}
```
The last constructor parameter converts the amount into the singular or plural Component of your currency.
In case of an ItemStack as object it might also convert the ItemStack into a translatable Component.