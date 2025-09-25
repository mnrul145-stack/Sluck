# rekber
 Solusi Aman Transaksi Digital.Jual Beli Tanpa Cemas Kami Jadi Perantara!
import { useState, useEffect } from 'react';
import { Button } from "/components/ui/button";
import { Input } from "/components/ui/input";
import { Label } from "/components/ui/label";
import {
  Card,
  CardContent,
  CardDescription,
  CardFooter,
  CardHeader,
  CardTitle,
} from "/components/ui/card";
import {
  Select,
  SelectContent,
  SelectItem,
  SelectTrigger,
  SelectValue,
} from "@/components/ui/select";

interface Product {
  id: string;
  name: string;
  price: number;
  description: string;
  category: string;
  artist: string;
  rating: number;
  reviewCount: number;
  inStock: boolean;
}

interface CartItem {
  product: Product;
  quantity: number;
}

interface Review {
  id: string;
  productId: string;
  userName: string;
  rating: number;
  comment: string;
  date: string;
}

interface Order {
  id: string;
  items: CartItem[];
  total: number;
  status: 'pending' | 'processing' | 'shipped' | 'delivered';
  orderDate: string;
  estimatedDelivery?: string;
  trackingNumber?: string;
}

const ECommercePlatform = () => {
  const [products, setProducts] = useState<Product[]>([
    {
      id: '1',
      name: 'Handmade Ceramic Mug',
      price: 35.99,
      description: 'Beautiful hand-thrown ceramic mug with unique glaze pattern',
      category: 'Home Decor',
      artist: 'Clay Creations',
      rating: 4.8,
      reviewCount: 24,
      inStock: true
    },
    {
      id: '2',
      name: 'Original Oil Painting',
      price: 299.99,
      description: 'Landscape oil painting on canvas, signed by the artist',
      category: 'Art',
      artist: 'Nature\'s Palette',
      rating: 4.9,
      reviewCount: 12,
      inStock: true
    },
    {
      id: '3',
      name: 'Handcrafted Leather Wallet',
      price: 49.99,
      description: 'Premium leather wallet with hand-stitched details',
      category: 'Accessories',
      artist: 'Leather Crafts',
      rating: 4.7,
      reviewCount: 18,
      inStock: true
    },
    {
      id: '4',
      name: 'Handmade Soap Collection',
      price: 24.99,
      description: 'Set of 4 natural handmade soaps with essential oils',
      category: 'Wellness',
      artist: 'Pure Soaps',
      rating: 4.6,
      reviewCount: 31,
      inStock: true
    }
  ]);

  const [cart, setCart] = useState<CartItem[]>([]);
  const [orders, setOrders] = useState<Order[]>([]);
  const [reviews, setReviews] = useState<Review[]>([
    {
      id: '1',
      productId: '1',
      userName: 'Sarah M.',
      rating: 5,
      comment: 'Absolutely love this mug! The craftsmanship is exceptional and it feels perfect in my hands.',
      date: '2024-01-15'
    },
    {
      id: '2',
      productId: '1',
      userName: 'John D.',
      rating: 4,
      comment: 'Beautiful piece, arrived well packaged. Would buy again!',
      date: '2024-01-10'
    }
  ]);
  const [selectedCategory, setSelectedCategory] = useState<string>('all');
  const [currentView, setCurrentView] = useState<'products' | 'cart' | 'checkout' | 'orders'>('products');
  const [orderSuccess, setOrderSuccess] = useState(false);

  const addToCart = (product: Product) => {
    setCart(prevCart => {
      const existingItem = prevCart.find(item => item.product.id === product.id);
      if (existingItem) {
        return prevCart.map(item =>
          item.product.id === product.id
            ? { ...item, quantity: item.quantity + 1 }
            : item
        );
      }
      return [...prevCart, { product, quantity: 1 }];
    });
  };

  const removeFromCart = (productId: string) => {
    setCart(prevCart => prevCart.filter(item => item.product.id !== productId));
  };

  const updateQuantity = (productId: string, quantity: number) => {
    if (quantity <= 0) {
      removeFromCart(productId);
      return;
    }
    setCart(prevCart =>
      prevCart.map(item =>
        item.product.id === productId
          ? { ...item, quantity }
          : item
      )
    );
  };

  const getCartTotal = () => {
    return cart.reduce((total, item) => total + (item.product.price * item.quantity), 0);
  };

  const placeOrder = () => {
    const newOrder: Order = {
      id: `ORD-${Date.now()}`,
      items: [...cart],
      total: getCartTotal(),
      status: 'pending',
      orderDate: new Date().toISOString().split('T')[0],
      estimatedDelivery: new Date(Date.now() + 7 * 24 * 60 * 60 * 1000).toISOString().split('T')[0],
      trackingNumber: `TRK-${Math.random().toString(36).substr(2, 9).toUpperCase()}`
    };
    
    setOrders(prevOrders => [newOrder, ...prevOrders]);
    setCart([]);
    setOrderSuccess(true);
    setTimeout(() => setOrderSuccess(false), 3000);
    setCurrentView('orders');
  };

  const filteredProducts = selectedCategory === 'all' 
    ? products 
    : products.filter(product => product.category === selectedCategory);

  const categories = ['all', ...new Set(products.map(p => p.category))];

  return (
    <div className="min-h-screen bg-background">
      {/* Header */}
      <header className="bg-primary text-primary-foreground py-4 px-6">
        <div className="container mx-auto flex justify-between items-center">
          <h1 className="text-2xl font-bold">Artisan Marketplace</h1>
          <nav className="flex space-x-6">
            <button 
              onClick={() => setCurrentView('products')}
              className="hover:text-accent transition-colors"
            >
              Products
            </button>
            <button 
              onClick={() => setCurrentView('orders')}
              className="hover:text-accent transition-colors"
            >
              My Orders
            </button>
            <button 
              onClick={() => setCurrentView('cart')}
              className="relative hover:text-accent transition-colors"
            >
              Cart
              {cart.length > 0 && (
                <span className="absolute -top-2 -right-2 bg-accent text-accent-foreground rounded-full w-5 h-5 text-xs flex items-center justify-center">
                  {cart.reduce((total, item) => total + item.quantity, 0)}
                </span>
              )}
            </button>
          </nav>
        </div>
      </header>

      <main className="container mx-auto p-6">
        {orderSuccess && (
          <div className="bg-green-100 border border-green-400 text-green-700 px-4 py-3 rounded mb-6">
            Order placed successfully! Tracking number: {orders[0]?.trackingNumber}
          </div>
        )}

        {currentView === 'products' && (
          <div>
            <div className="flex justify-between items-center mb-6">
              <h2 className="text-3xl font-bold text-foreground">Handmade Products</h2>
              <Select value={selectedCategory} onValueChange={setSelectedCategory}>
                <SelectTrigger className="w-[180px]">
                  <SelectValue placeholder="Filter by category" />
                </SelectTrigger>
                <SelectContent>
                  {categories.map(category => (
                    <SelectItem key={category} value={category}>
                      {category.charAt(0).toUpperCase() + category.slice(1)}
                    </SelectItem>
                  ))}
                </SelectContent>
              </Select>
            </div>

            <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6">
              {filteredProducts.map(product => (
                <Card key={product.id} className="overflow-hidden">
                  <div className="aspect-square bg-muted">
                    <img 
                      src={`https://placeholder-image-service.onrender.com/image/400x400?prompt=Handmade ${product.name} by ${product.artist}&id=${product.id}`}
                      alt={`Handcrafted ${product.name} created by ${product.artist}`}
                      className="w-full h-full object-cover"
                    />
                  </div>
                  <CardHeader>
                    <CardTitle className="text-lg">{product.name}</CardTitle>
                    <CardDescription>By {product.artist}</CardDescription>
                  </CardHeader>
                  <CardContent>
                    <p className="text-muted-foreground mb-2">{product.description}</p>
                    <div className="flex items-center justify-between mb-3">
                      <span className="text-2xl font-bold text-foreground">${product.price}</span>
                      <div className="flex items-center">
                        <span className="text-yellow-500">★</span>
                        <span className="ml-1 text-sm text-muted-foreground">
                          {product.rating} ({product.reviewCount} reviews)
                        </span>
                      </div>
                    </div>
                  </CardContent>
                  <CardFooter>
                    <Button 
                      onClick={() => addToCart(product)}
                      disabled={!product.inStock}
                      className="w-full"
                    >
                      {product.inStock ? 'Add to Cart' : 'Out of Stock'}
                    </Button>
                  </CardFooter>
                </Card>
              ))}
            </div>
          </div>
        )}

        {currentView === 'cart' && (
          <div>
            <h2 className="text-3xl font-bold text-foreground mb-6">Shopping Cart</h2>
            {cart.length === 0 ? (
              <Card>
                <CardContent className="p-6 text-center">
                  <p className="text-muted-foreground">Your cart is empty</p>
                  <Button 
                    onClick={() => setCurrentView('products')}
                    className="mt-4"
                  >
                    Continue Shopping
                  </Button>
                </CardContent>
              </Card>
            ) : (
              <div className="space-y-4">
                {cart.map(item => (
                  <Card key={item.product.id}>
                    <CardContent className="p-4 flex items-center justify-between">
                      <div className="flex items-center space-x-4">
                        <div className="w-16 h-16 bg-muted rounded">
                          <img 
                            src={`https://placeholder-image-service.onrender.com/image/64x64?prompt=Handmade ${item.product.name}&id=${item.product.id}-thumb`}
                            alt={`Thumbnail of ${item.product.name}`}
                            className="w-full h-full object-cover rounded"
                          />
                        </div>
                        <div>
                          <h3 className="font-semibold">{item.product.name}</h3>
                          <p className="text-muted-foreground">${item.product.price}</p>
                        </div>
                      </div>
                      <div className="flex items-center space-x-2">
                        <Button
                          size="sm"
                          variant="outline"
                          onClick={() => updateQuantity(item.product.id, item.quantity - 1)}
                        >
                          -
                        </Button>
                        <span className="w-8 text-center">{item.quantity}</span>
                        <Button
                          size="sm"
                          variant="outline"
                          onClick={() => updateQuantity(item.product.id, item.quantity + 1)}
                        >
                          +
                        </Button>
                        <Button
                          variant="ghost"
                          size="sm"
                          onClick={() => removeFromCart(item.product.id)}
                        >
                          Remove
                        </Button>
                      </div>
                    </CardContent>
                  </Card>
                ))}
                <Card>
                  <CardContent className="p-6">
                    <div className="flex justify-between items-center mb-4">
                      <span className="text-xl font-semibold">Total:</span>
                      <span className="text-2xl font-bold text-foreground">${getCartTotal().toFixed(2)}</span>
                    </div>
                    <Button 
                      onClick={() => setCurrentView('checkout')}
                      className="w-full"
                      size="lg"
                    >
                      Proceed to Checkout
                    </Button>
                  </CardContent>
                </Card>
              </div>
            )}
          </div>
        )}

        {currentView === 'checkout' && (
          <div className="max-w-2xl mx-auto">
            <h2 className="text-3xl font-bold text-foreground mb-6">Checkout</h2>
            <Card>
              <CardHeader>
                <CardTitle>Order Summary</CardTitle>
              </CardHeader>
              <CardContent className="space-y-4">
                {cart.map(item => (
                  <div key={item.product.id} className="flex justify-between">
                    <span>{item.quantity} x {item.product.name}</span>
                    <span>${(item.product.price * item.quantity).toFixed(2)}</span>
                  </div>
                ))}
                <div className="border-t pt-4">
                  <div className="flex justify-between font-semibold">
                    <span>Total:</span>
                    <span>${getCartTotal().toFixed(2)}</span>
                  </div>
                </div>
              </CardContent>
            </Card>

            <Card className="mt-6">
              <CardHeader>
                <CardTitle>Payment Information</CardTitle>
              </CardHeader>
              <CardContent className="space-y-4">
                <div className="grid grid-cols-2 gap-4">
                  <div className="space-y-2">
                    <Label htmlFor="cardNumber">Card Number</Label>
                    <Input id="cardNumber" placeholder="1234 5678 9012 3456" />
                  </div>
                  <div className="space-y-2">
                    <Label htmlFor="expiry">Expiry Date</Label>
                    <Input id="expiry" placeholder="MM/YY" />
                  </div>
                </div>
                <div className="grid grid-cols-2 gap-4">
                  <div className="space-y-2">
                    <Label htmlFor="cvv">CVV</Label>
                    <Input id="cvv" placeholder="123" />
                  </div>
                  <div className="space-y-2">
                    <Label htmlFor="name">Name on Card</Label>
                    <Input id="name" placeholder="John Doe" />
                  </div>
                </div>
              </CardContent>
              <CardFooter>
                <Button onClick={placeOrder} className="w-full" size="lg">
                  Place Order - ${getCartTotal().toFixed(2)}
                </Button>
              </CardFooter>
            </Card>
          </div>
        )}

        {currentView === 'orders' && (
          <div>
            <h2 className="text-3xl font-bold text-foreground mb-6">My Orders</h2>
            {orders.length === 0 ? (
              <Card>
                <CardContent className="p-6 text-center">
                  <p className="text-muted-foreground">No orders yet</p>
                  <Button 
                    onClick={() => setCurrentView('products')}
                    className="mt-4"
                  >
                    Start Shopping
                  </Button>
                </CardContent>
              </Card>
            ) : (
              <div className="space-y-4">
                {orders.map(order => (
                  <Card key={order.id}>
                    <CardHeader>
                      <div className="flex justify-between items-start">
                        <div>
                          <CardTitle>Order #{order.id}</CardTitle>
                          <CardDescription>
                            Placed on {new Date(order.orderDate).toLocaleDateString()}
                          </CardDescription>
                        </div>
                        <div className={`px-3 py-1 rounded-full text-sm font-medium ${
                          order.status === 'delivered' ? 'bg-green-100 text-green-800' :
                          order.status === 'shipped' ? 'bg-blue-100 text-blue-800' :
                          order.status === 'processing' ? 'bg-yellow-100 text-yellow-800' :
                          'bg-gray-100 text-gray-800'
                        }`}>
                          {order.status.charAt(0).toUpperCase() + order.status.slice(1)}
                        </div>
                      </div>
                    </CardHeader>
                    <CardContent>
                      <div className="space-y-2 mb-4">
                        {order.items.map(item => (
                          <div key={item.product.id} className="flex justify-between">
                            <span>{item.quantity} x {item.product.name}</span>
                            <span>${(item.product.price * item.quantity).toFixed(2)}</span>
                          </div>
                        ))}
                      </div>
                      <div className="border-t pt-4">
                        <div className="flex justify-between font-semibold">
                          <span>Total:</span>
                          <span>${order.total.toFixed(2)}</span>
                        </div>
                      </div>
                      {order.trackingNumber && (
                        <div className="mt-4 p-3 bg-muted rounded">
                          <p className="text-sm font-medium">Tracking Number: {order.trackingNumber}</p>
                          {order.estimatedDelivery && (
                            <p className="text-sm text-muted-foreground">
                              Estimated Delivery: {new Date(order.estimatedDelivery).toLocaleDateString()}
                            </p>
                          )}
                        </div>
                      )}
                    </CardContent>
                  </Card>
                ))}
              </div>
            )}
          </div>
        )}
      </main>

      <footer className="bg-muted py-8 px-6 mt-12">
        <div className="container mx-auto text-center">
          <p className="text-muted-foreground">
            © 2024 Artisan Marketplace. Supporting local artists and small businesses.
          </p>
        </div>
      </footer>
    </div>
  );
};

export default ECommercePlatform;
