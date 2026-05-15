# product_card

A reusable Flutter widget that displays a product card for e-commerce apps.

## Features

- Shows product image, title, price, and star rating
- Add-to-cart button built in
- Handles broken image URLs with a fallback icon
- Works with any product data — just pass in the values

## Usage

```dart
import 'package:product_card/product_card.dart';

ProductCard(
  title: 'Wireless Headphones',
  price: 49.99,
  rating: 4.5,
  imageUrl: 'https://example.com/image.jpg',
  onTap: () {
    // navigate to product detail
  },
  onAddToCart: () {
    // add to cart
  },
)
```

## Installation

Add this to your `pubspec.yaml`:

```yaml
dependencies:
  product_card:
    git:
      url: https://github.com/ZiadElAmin/product_card
```
