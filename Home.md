I am not actively working on this codebase, but occasionally I get requests for clarification, that I may be able to answer (if I don't answer, I'm sorry, this isn't a project I'm thinking about much anymore). 

Code pulled from the "Shotput" codebase that probably maps to `get_item_dictionary_from_list`. Unedited.

**Note**: if you see "sku" it has probably been replaced be "item" in the current version of the codebase. There may be other updates that I have done to the BoxPackingAPI codebase that are no longer in sync with the original codebase since it was detached.

```
def get_sku_dictionary_from_list(skus):
    '''
    Takes a list of SimpleSkus and translates into dictionary format
    Args:
        skus (List[SimpleSku]) OR (List[SkuTuple])
    Returns
        Dict[str, Dict[{
            'sku': SimpleSku,
            'quantity': int
        }]]
        A dictionary with sku numbers as keys and a dict with 'sku' and
        'quantity', containing the related SimpleSku and the quantity originally
        in `skus`.
    '''
    simple_skus = {}
    qty_per_sku = Counter()
    for sku in skus:
        qty_per_sku[sku.sku_number] += 1
        if sku.sku_number not in simple_skus:
            simple_skus[sku.sku_number] = sku
    return {sku_number: {'sku': sku, 'quantity': qty_per_sku[sku_number]}
            for sku_number, sku in simple_skus.iteritems()}
```