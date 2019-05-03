User:
  username: must be unique,
  password: must be 6 characters

Product:
  name,
  price,
  description,
  categoryId,
  imageUrl,
  quantity

Category:
  name,
  description

Order:
  userId,
  status: enum { "cart": 0, "ordered": 1, "delivered": 2 },
  price: sum of all productId,
  paid

OrderProduct:
  orderId,
  productId,
  quantity: default 1

