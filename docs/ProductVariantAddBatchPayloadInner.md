

# ProductVariantAddBatchPayloadInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**productId** | **String** |  | 
**combination** | [**Seq&lt;ProductVariantAddBatchPayloadInnerCombinationInner&gt;**](ProductVariantAddBatchPayloadInnerCombinationInner.md) | A unique combination that contains an array of options and their values, which form a variation. | 
**name** | **String** |  |  [optional]
**description** | **String** |  |  [optional]
**shortDescription** | **String** |  |  [optional]
**sku** | **String** |  | 
**model** | **String** |  |  [optional]
**price** | **BigDecimal** |  |  [optional]
**oldPrice** | **BigDecimal** |  |  [optional]
**costPrice** | **BigDecimal** |  |  [optional]
**specialPrice** | **BigDecimal** |  |  [optional]
**spriceCreate** | **String** |  |  [optional]
**spriceExpire** | **String** |  |  [optional]
**advancedPrices** | [**Seq&lt;ProductUpdateBatchPayloadInnerAdvancedPricesInner&gt;**](ProductUpdateBatchPayloadInnerAdvancedPricesInner.md) |  |  [optional]
**metaTitle** | **BigDecimal** |  |  [optional]
**metaDescription** | **BigDecimal** |  |  [optional]
**metaKeywords** | **Seq&lt;String&gt;** |  |  [optional]
**categoriesIds** | **Seq&lt;String&gt;** |  |  [optional]
**storesIds** | **Seq&lt;String&gt;** |  |  [optional]
**weight** | **BigDecimal** |  |  [optional]
**width** | **BigDecimal** |  |  [optional]
**height** | **BigDecimal** |  |  [optional]
**length** | **BigDecimal** |  |  [optional]
**weightUnit** | **String** |  |  [optional]
**warehouseId** | **String** |  |  [optional]
**quantity** | **BigDecimal** |  |  [optional]
**manageStock** | **Boolean** |  |  [optional]
**minOrderQuantity** | **Int** |  |  [optional]
**maxOrderQuantity** | **Int** |  |  [optional]
**inStock** | **Boolean** |  |  [optional]
**storeId** | **String** |  |  [optional]
**langId** | **String** |  |  [optional]
**taxClassId** | **String** |  |  [optional]
**backorderStatus** | **String** |  |  [optional]
**status** | **String** |  |  [optional]
**visible** | **String** |  |  [optional]
**isVirtual** | **Boolean** |  |  [optional]
**downloadable** | **Boolean** |  |  [optional]
**isDefault** | **Boolean** |  |  [optional]
**upc** | **String** |  |  [optional]
**isbn** | **String** |  |  [optional]
**mpn** | **String** |  |  [optional]
**ean** | **String** |  |  [optional]
**barcode** | **String** |  |  [optional]
**availableForSale** | **Boolean** |  |  [optional]
**isFreeShipping** | **Boolean** |  |  [optional]
**taxable** | **Boolean** |  |  [optional]
**seoUrl** | **String** |  |  [optional]
**manufacturerId** | **String** |  |  [optional]
**harmonizedSystemCode** | **String** |  |  [optional]
**marketplaceItemProperties** | **Any** |  |  [optional]
**images** | [**Seq&lt;ProductAddBatchPayloadInnerImagesInner&gt;**](ProductAddBatchPayloadInnerImagesInner.md) |  |  [optional]
**productImagesIds** | **Seq&lt;String&gt;** |  |  [optional]
**relatedProductsIds** | **Seq&lt;String&gt;** |  |  [optional]
**upSellProductsIds** | **Seq&lt;String&gt;** |  |  [optional]
**crossSellProductsIds** | **Seq&lt;String&gt;** |  |  [optional]



