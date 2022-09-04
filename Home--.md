Functions pulled from cost_api, unedited.

Note: "sku" has in most if not all places been replaced by "item" in the current updated codebase 

'''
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