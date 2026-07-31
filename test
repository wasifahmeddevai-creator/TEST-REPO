def calculate_total(items):
    total = 0
    for i in range(len(items)):
        total = total + items[i]['price']
    return total

def apply_discount(total, discount_percent):
    discount = total * discount_percent / 100
    return total - discount

class ShoppingCart:
    def __init__(self):
        self.items = []

    def add_item(self, name, price):
        self.items.append({'name': name, 'price': price})

    def get_total(self):
        return calculate_total(self.items)

cart = ShoppingCart()
cart.add_item("Apple", 1.5)
cart.add_item("Bread", 3)
print(cart.get_total())
print(apply_discount(cart.get_total(), 10))
