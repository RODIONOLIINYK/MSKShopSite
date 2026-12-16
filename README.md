<div align="center">

# MSK Shop

A **content-based recommender** for a multilingual Django storefront.

[![Text features · TF-IDF](https://img.shields.io/badge/Text%20features-TF--IDF-345BB5)](SmartZamovApp/views.py#L54-L79) [![Similarity · Cosine](https://img.shields.io/badge/Similarity-Cosine-7547AD)](SmartZamovApp/views.py#L82-L101) [![Retrieval · k-NN](https://img.shields.io/badge/Retrieval-k--NN-087A72)](#ranking-method)

![scikit-learn](https://img.shields.io/badge/scikit--learn-E48118?logo=scikitlearn&logoColor=white) ![Django 5.1](https://img.shields.io/badge/Django%205.1-0A5540?logo=django&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-365A94?logo=numpy&logoColor=white)

[Ranking method](#ranking-method) · [Implementation](SmartZamovApp/views.py) · [Data model](SmartZamovApp/models.py) · [Storefront](#storefront)

</div>

---

I built a similar-products feature that works without purchase history. Given one item, it finds up to **five alternatives** using product text, price and catalogue attributes. The result appears directly on the product detail page.

## Ranking method

In [`get_product_vectors`](SmartZamovApp/views.py), I combined up to **1,000 TF-IDF features** with four structured values. Each candidate is represented relative to the item the shopper is viewing.

| Signal | Representation |
|:---|:---|
| Name and description | TF-IDF vector fitted on the catalogue |
| Price | Normalized against the catalogue price range |
| Category | 0.7 for a match, otherwise 0 |
| Brand | 1 for a match, otherwise 0 |
| Tags | 1 if the products share at least one tag, otherwise 0 |

[`find_similar_products`](SmartZamovApp/views.py) fits a cosine nearest-neighbor index over these vectors. It requests one extra neighbor, removes the current product by ID and returns up to five matches.

```python
# Inside the Django application, given an existing Product instance
from SmartZamovApp.views import find_similar_products

alternatives = find_similar_products(product, top_n=5)
```

### Design trade-off

A new product can participate as soon as it has catalogue attributes. Because the match features depend on the current product, this implementation rebuilds the vectors and search index for each query. For a larger catalogue, the text vectors could be cached and a smaller candidate set reranked with the structured features.

## Storefront

The [URL routes](SmartZamovProj/urls.py) connect product pages, cart updates, checkout and order history. [Translated fields](SmartZamovApp/translation.py) and [templates](templates/) support the multilingual catalogue. [Order and OrderItem](SmartZamovApp/models.py) store purchases and their line items.

Development requires the [Python dependencies](requirements.txt), fresh local settings, an isolated database and sandbox payment services. Use synthetic orders and keep credentials, uploads and logs outside version control.
