# green-thumb-React-Redux-E-commerce


### redux/store.js
```
import { configureStore } from '@reduxjs/toolkit';
import cartReducer from './cartSlice';

export const store = configureStore({
  reducer: { cart: cartReducer },
});
```

### redux/cartSlice.js
```
import { createSlice } from '@reduxjs/toolkit';

const initialState = { items: [], totalQuantity: 0, totalPrice: 0 };

const cartSlice = createSlice({
  name: 'cart',
  initialState,
  reducers: {
    addItem: (state, action) => {
      const item = { ...action.payload, quantity: 1 };
      state.items.push(item);
      state.totalQuantity += 1;
      state.totalPrice += item.price;
    },
    increaseQuantity: (state, action) => {
      const item = state.items.find(i => i.id === action.payload);
      item.quantity += 1;
      state.totalQuantity += 1;
      state.totalPrice += item.price;
    },
    decreaseQuantity: (state, action) => {
      const item = state.items.find(i => i.id === action.payload);
      if (item.quantity > 0) {
        item.quantity -= 1;
        state.totalQuantity -= 1;
        state.totalPrice -= item.price;
      }
    },
    removeItem: (state, action) => {
      const index = state.items.findIndex(i => i.id === action.payload);
      state.totalQuantity -= state.items[index].quantity;
      state.totalPrice -= state.items[index].price * state.items[index].quantity;
      state.items.splice(index, 1);
    }
  }
});
export const { addItem, increaseQuantity, decreaseQuantity, removeItem } = cartSlice.actions;
export default cartSlice.reducer;

```


### components/Header.js
```
import { Link } from 'react-router-dom';
import { useSelector } from 'react-redux';

function Header() {
  const totalItems = useSelector(state => state.cart.totalQuantity);
  return (
    <header>
      <Link to="/products">Products</Link>
      <Link to="/cart">Cart ({totalItems})</Link>
    </header>
  );
}
export default Header;
```

### components/ProductCard.js
```
import { useDispatch } from 'react-redux';
import { addItem } from '../redux/cartSlice';

function ProductCard({ plant }) {
  const dispatch = useDispatch();
  return (
    <div>
      <img src={plant.image} alt={plant.name} width="120"/>
      <h3>{plant.name}</h3>
      <p>${plant.price}</p>
      <button onClick={() => dispatch(addItem(plant))}>Add to Cart</button>
    </div>
  );
}
export default ProductCard;
```

### pages/LandingPage.js
```
import { useNavigate } from 'react-router-dom';
function LandingPage() {
  const navigate = useNavigate();
  return (
    <div style={{ backgroundImage: "url('/assets/bg.jpg')", height: '100vh', textAlign: 'center' }}>
      <h1>GreenThumb</h1>
      <p>Your one-stop shop for beautiful houseplants!</p>
      <button onClick={() => navigate('/products')}>Get Started</button>
    </div>
  );
}
export default LandingPage;

```

### pages/ProductListing.js
```
import ProductCard from '../components/ProductCard';

const plants = [
  { id: 1, name: "Aloe Vera", price: 15, image: "/assets/plant1.jpg", category: "Succulent" },
  { id: 2, name: "Fiddle Leaf Fig", price: 45, image: "/assets/plant2.jpg", category: "Tree" },
  { id: 3, name: "Snake Plant", price: 25, image: "/assets/plant3.jpg", category: "Indoor" },
  // Add three more plants as required
];

function ProductListing() {
  return (
    <div style={{ display: 'flex', flexWrap: 'wrap', gap: '20px' }}>
      {plants.map(plant => <ProductCard key={plant.id} plant={plant} />)}
    </div>
  );
}
export default ProductListing;
```

### pages/ShoppingCart.js
```
import { useSelector, useDispatch } from 'react-redux';
import { increaseQuantity, decreaseQuantity, removeItem } from '../redux/cartSlice';

function ShoppingCart() {
  const cart = useSelector(state => state.cart);
  const dispatch = useDispatch();

  return (
    <div>
      <h2>Shopping Cart</h2>
      <p>Total Items: {cart.totalQuantity}</p>
      <p>Total Price: ${cart.totalPrice}</p>
      {cart.items.map(item => (
        <div key={item.id}>
          <img src={item.image} alt={item.name} width="80"/>
          <h4>{item.name}</h4>
          <p>${item.price} x {item.quantity}</p>
          <button onClick={() => dispatch(increaseQuantity(item.id))}>+</button>
          <button onClick={() => dispatch(decreaseQuantity(item.id))}>-</button>
          <button onClick={() => dispatch(removeItem(item.id))}>Delete</button>
        </div>
      ))}
      <button onClick={() => alert("Coming Soon")}>Checkout</button>
    </div>
  );
}
export default ShoppingCart;

```


