---
'@commercetools/platform-sdk': minor
---

**Api changes**

<details>
<summary>Added Resource(s)</summary>

- added resource `/{projectKey}/extensions/validate`

</details>

<details>
<summary>Added Type(s)</summary>

- added type `AgentCustomFieldLabels`
- added type `AgentCustomFieldsMisconfiguredWarning`
- added type `AgentCustomFieldsNotExtractedWarning`
- added type `AgentMissingCurrencyError`
- added type `AgentProductsNotAvailableError`
- added type `AgentProductsNotAvailableWarning`
- added type `AgentRequiredCustomFieldsMissingWarning`
- added type `AgentShoppingListUnresolvedError`
- added type `AgentUnavailableProduct`
- added type `AgentUnresolvedProduct`
- added type `AgentUnresolvedProductReason`
- added type `GraphQLAgentMissingCurrencyError`
- added type `GraphQLAgentShoppingListUnresolvedError`
- added type `CartDiscountSetParticipateInBestDealSelectionAction`
- added type `CategoryAddStoreWithDescendantsAction`
- added type `CategoryRemoveStoreWithDescendantsAction`
- added type `CategorySetStoresWithDescendantsAction`
- added type `LanguageNotConfiguredError`
- added type `SearchFeatureNotEnabledError`
- added type `TooManyRequestsError`
- added type `GraphQLLanguageNotConfiguredError`
- added type `GraphQLSearchFeatureNotEnabledError`
- added type `GraphQLTooManyRequestsError`
- added type `RecurringOrderNowRequestedMessage`
- added type `RecurringOrderNowRequestedMessagePayload`
- added type `ProductDiscountValueFixed`
- added type `ProductDiscountValueFixedDraft`
- added type `ProductDiscountSetCustomFieldAction`
- added type `ProductDiscountSetCustomTypeAction`
- added type `ProductSetProductVariantTaxClassAction`
- added type `ProductSetTaxClassAction`
- added type `RecurrencePolicySetMinDaysBetweenOrdersAction`
- added type `RecurringOrderRequestOrderNowAction`
- added type `ManagedTaxRateDraft`
- added type `ManagedTaxRates`
- added type `ManagedTaxRatesDraft`
- added type `TaxClassRate`
- added type `TaxClassRates`
- added type `TaxClassRatesDraft`
- added type `TaxCategoryAddManagedTaxRateAction`
- added type `TaxCategoryAddTaxClassAction`
- added type `TaxCategoryChangeManagedTaxRateAction`
- added type `TaxCategoryRemoveManagedTaxRateAction`
- added type `TaxCategoryRemoveTaxClassAction`
- added type `TaxCategoryRemoveTaxClassRateAction`
- added type `TaxCategorySetTaxClassRateAction`
- added type `VariantSetTaxClassAction`
- added type `StoreSettingOngoingWarning`

</details>

<details>
<summary>Required Property(s)</summary>

- changed property `prompt` of type `AgentResponsesRequest` to be optional

</details>

<details>
<summary>Added Property(s)</summary>

- added property `unresolvedProducts` to type `AgentProductsNotFoundError`
- added property `unresolvedProducts` to type `AgentProductsNotFoundWarning`
- added property `shoppingList` to type `AgentResponsesPayload`
- added property `shoppingList` to type `AgentResponsesRequest`
- added property `participateInBestDealSelection` to type `CartDiscount`
- added property `participateInBestDealSelection` to type `CartDiscountDraft`
- added property `warnings` to type `Category`
- added property `isPlatformClient` to type `ClientLogging`
- added property `isPlatformClient` to type `CreatedBy`
- added property `isPlatformClient` to type `LastModifiedBy`
- added property `oldBusinessUnit` to type `OrderBusinessUnitSetMessage`
- added property `oldBusinessUnit` to type `OrderBusinessUnitSetMessagePayload`
- added property `priceMode` to type `LineItemImportDraft`
- added property `totalPrice` to type `LineItemImportDraft`
- added property `custom` to type `ProductDiscount`
- added property `custom` to type `ProductDiscountDraft`
- added property `taxClass` to type `Product`
- added property `taxClass` to type `ProductDraft`
- added property `taxClass` to type `ProductProjection`
- added property `taxClass` to type `ProductVariant`
- added property `taxClass` to type `ProductVariantDraft`
- added property `taxClass` to type `ProductAddVariantAction`
- added property `minDaysBetweenOrders` to type `RecurrencePolicy`
- added property `minDaysBetweenOrders` to type `RecurrencePolicyDraft`
- added property `classRates` to type `TaxCategory`
- added property `managedRates` to type `TaxCategory`
- added property `managedRates` to type `TaxCategoryDraft`
- added property `classRates` to type `TaxCategoryDraft`
- added property `taxClass` to type `VariantData`
- added property `taxClass` to type `VariantDraft`

</details>

<details>
<summary>Changed Property(s)</summary>

- :warning: changed property `count` of type `ReviewRatingStatistics` from type `integer` to `number`

</details>

<details>
<summary>Removed Property(s)</summary>

- :warning: removed property `oldbusinessUnit` from type `OrderBusinessUnitSetMessage`
- :warning: removed property `oldbusinessUnit` from type `OrderBusinessUnitSetMessagePayload`

</details>

<details>
<summary>Deprecated Property(s)</summary>

- property `AgentProductsNotFoundWarning::products` is removed

</details>

<details>
<summary>Removed Enum(s)</summary>

- :warning: removed enum `product-tailoring` from type `ResourceTypeId`
- :warning: removed enum `reservation` from type `ResourceTypeId`

</details>

<details>
<summary>Added Enum(s)</summary>

- added enum `ProductEnrichmentAgent` to type `AttributionSource`
- added enum `product-discount` to type `ResourceTypeId`

</details>

<details>
<summary>Added Method(s)</summary>

- added method `apiRoot.withProjectKey().extensions().validate().post()`

</details>
