<!DOCTYPE html>
<html lang="bn">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>DACCA BOOKS | পাঠের জন্য, পাঠকের জন্য</title>
  
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  
  <!-- React 18 & ReactDOM CDN -->
  <script src="https://unpkg.com/react@18/umd/react.production.min.js" crossorigin></script>
  <script src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js" crossorigin></script>
  
  <!-- Babel Standalone for JSX parsing -->
  <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>

  <!-- Firebase Compat CDNs for single-file web execution -->
  <script src="https://www.gstatic.com/firebasejs/10.12.0/firebase-app-compat.js"></script>
  <script src="https://www.gstatic.com/firebasejs/10.12.0/firebase-auth-compat.js"></script>
  <script src="https://www.gstatic.com/firebasejs/10.12.0/firebase-firestore-compat.js"></script>

  <style>
    /* Custom Scrollbar */
    .custom-scrollbar::-webkit-scrollbar { width: 4px; }
    .custom-scrollbar::-webkit-scrollbar-track { background: #f1f1f1; }
    .custom-scrollbar::-webkit-scrollbar-thumb { background: #10b981; border-radius: 4px; }
    
    /* Smooth Animations */
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .animate-fade-in { animation: fadeIn 0.3s ease-out forwards; }
    
    @keyframes slideInRight {
      from { transform: translateX(100%); }
      to { transform: translateX(0); }
    }
    .animate-slide-in-right { animation: slideInRight 0.3s cubic-bezier(0.16, 1, 0.3, 1) forwards; }
    
    .perspective-1000 { perspective: 1000px; }
  </style>
</head>
<body class="bg-[#F4F7F6] text-gray-800 font-sans antialiased selection:bg-emerald-500 selection:text-white">
  <div id="root"></div>

  <script type="text/babel">
    const { useState, useEffect, useMemo, useCallback } = React;

    // ================= FIREBASE INITIALIZATION =================
    const firebaseConfig = typeof __firebase_config !== 'undefined' ? JSON.parse(__firebase_config) : {
      apiKey: "mock-api-key",
      projectId: "mock-project-id"
    };

    if (!firebase.apps.length) {
      firebase.initializeApp(firebaseConfig);
    }
    const auth = firebase.auth();
    const db = firebase.firestore();
    const appId = typeof __app_id !== 'undefined' ? __app_id : 'dacca-books-pro-v2';

    const ADMIN_PASSWORD = "Akibup11l@w";
    const WHATSAPP_LINK = "https://wa.me/message/6PIPB3UNTSOGF1";

    const CATEGORIES = [
      'উপন্যাস (Fiction)', 'গল্প (Stories)', 'কবিতা (Poetry)', 'ইসলামিক (Islamic)', 
      'ইতিহাস (History)', 'রাজনীতি (Politics)', 'বিজ্ঞান (Science)', 
      'আত্মউন্নয়ন (Self-Help)', 'শিশু-কিশোর (Children)', 'জীবনী (Biography)'
    ];

    const INITIAL_BOOKS = [
      { title: "পথের পাঁচালী (Pather Panchali)", author: "বিভূতিভূষণ বন্দ্যোপাধ্যায়", publisher: "মিত্র ও ঘোষ", category: "উপন্যাস (Fiction)", regular_price: 500, selling_price: 375, stock: 20, cover_url: "https://images.unsplash.com/photo-1544947950-fa07a98d237f?auto=format&fit=crop&w=400&q=80", rating: 5, language: "Bengali", pages: 320, description: "A classic Bengali novel depicting village life." },
      { title: "প্যারাডক্সিক্যাল সাজিদ (Paradoxical Sajid)", author: "আরিফ আজাদ", publisher: "সমকালীন", category: "ইসলামিক (Islamic)", regular_price: 450, selling_price: 350, stock: 50, cover_url: "https://images.unsplash.com/photo-1571073748283-366a6a427ce7?auto=format&fit=crop&w=400&q=80", rating: 5, language: "Bengali", pages: 200, description: "A collection of short stories dealing with faith and logic." },
      { title: "Atomic Habits", author: "James Clear", publisher: "Penguin", category: "আত্মউন্নয়ন (Self-Help)", regular_price: 800, selling_price: 650, stock: 15, cover_url: "https://images.unsplash.com/photo-1589829085413-56de8ae18c73?auto=format&fit=crop&w=400&q=80", rating: 5, language: "English", pages: 320, description: "An easy & proven way to build good habits & break bad ones." }
    ];

    // ================= SVG ICON HELPERS =================
    const Icon = ({ path, size = 20, className = "", fill = "none", strokeWidth = 2 }) => (
      <svg 
        width={size} 
        height={size} 
        viewBox="0 0 24 24" 
        fill={fill} 
        stroke="currentColor" 
        strokeWidth={strokeWidth} 
        strokeLinecap="round" 
        strokeLinejoin="round" 
        className={className}
      >
        {path}
      </svg>
    );

    const MenuIcon = (p) => <Icon {...p} path={<><line x1="4" x2="20" y1="12" y2="12"/><line x1="4" x2="20" y1="6" y2="6"/><line x1="4" x2="20" y1="18" y2="18"/></>} />;
    const SearchIcon = (p) => <Icon {...p} path={<><circle cx="11" cy="11" r="8"/><path d="m21 21-4.3-4.3"/></>} />;
    const ShoppingCartIcon = (p) => <Icon {...p} path={<><circle cx="8" cy="21" r="1"/><circle cx="19" cy="21" r="1"/><path d="M2.05 2.05h2l2.66 12.42a2 2 0 0 0 2 1.58h9.78a2 2 0 0 0 1.95-1.57l1.65-7.43H5.12"/></>} />;
    const UserIcon = (p) => <Icon {...p} path={<><path d="M19 21v-2a4 4 0 0 0-4-4H9a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></>} />;
    const HomeIcon = (p) => <Icon {...p} path={<><path d="m3 9 9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"/><polyline points="9 22 9 12 15 12 15 22"/></>} />;
    const GridIcon = (p) => <Icon {...p} path={<><rect width="7" height="7" x="3" y="3" rx="1"/><rect width="7" height="7" x="14" y="3" rx="1"/><rect width="7" height="7" x="14" y="14" rx="1"/><rect width="7" height="7" x="3" y="14" rx="1"/></>} />;
    const BookOpenIcon = (p) => <Icon {...p} path={<><path d="M2 3h6a4 4 0 0 1 4 4v14a3 3 0 0 0-3-3H2z"/><path d="M22 3h-6a4 4 0 0 0-4 4v14a3 3 0 0 1 3-3h7z"/></>} />;
    const ChevronRightIcon = (p) => <Icon {...p} path={<path d="m9 18 6-6-6-6"/>} />;
    const StarIcon = (p) => <Icon {...p} path={<polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/>} />;
    const MinusIcon = (p) => <Icon {...p} path={<path d="M5 12h14"/>} />;
    const PlusIcon = (p) => <Icon {...p} path={<path d="M5 12h14M12 5v14"/>} />;
    const Trash2Icon = (p) => <Icon {...p} path={<><path d="3 6h18"/><path d="M19 6v14c0 1-1 2-2 2H7c-1 0-2-1-2-2V6"/><path d="M8 6V4c0-1 1-2 2-2h4c1 0 2 1 2 2v2"/><line x1="10" x2="10" y1="11" y2="17"/><line x1="14" x2="14" y1="11" y2="17"/></>} />;
    const XIcon = (p) => <Icon {...p} path={<><path d="M18 6 6 18"/><path d="m6 6 12 12"/></>} />;
    const CheckCircleIcon = (p) => <Icon {...p} path={<><path d="22 11.08V12a10 10 0 1 1-5.93-9.14"/><polyline points="22 4 12 14.01 9 11.01"/></>} />;
    const PackageIcon = (p) => <Icon {...p} path={<><path d="m7.5 4.27 9 5.15"/><path d="M21 8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73l7 4a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16Z"/><path d="m3.3 7 8.7 5 8.7-5"/><path d="M12 22V12"/></>} />;
    const LayoutDashboardIcon = (p) => <Icon {...p} path={<><rect width="7" height="9" x="3" y="3" rx="1"/><rect width="7" height="5" x="14" y="3" rx="1"/><rect width="7" height="9" x="14" y="12" rx="1"/><rect width="7" height="5" x="3" y="16" rx="1"/></>} />;
    const SettingsIcon = (p) => <Icon {...p} path={<><path d="M12.22 2h-.44a2 2 0 0 0-2 2v.18a2 2 0 0 1-1 1.73l-.43.25a2 2 0 0 1-2 0l-.15-.08a2 2 0 0 0-2.73.73l-.22.38a2 2 0 0 0 .73 2.73l.15.1a2 2 0 0 1 1 1.72v.51a2 2 0 0 1-1 1.74l-.15.09a2 2 0 0 0-.73 2.73l.22.38a2 2 0 0 0 2.73.73l.15-.08a2 2 0 0 1 2 0l.43.25a2 2 0 0 1 1 1.73V20a2 2 0 0 0 2 2h.44a2 2 0 0 0 2-2v-.18a2 2 0 0 1 1-1.73l.43-.25a2 2 0 0 1 2 0l.15.08a2 2 0 0 0 2.73-.73l.22-.38a2 2 0 0 0-.73-2.73l-.15-.08a2 2 0 0 1-1-1.74v-.5a2 2 0 0 1 1-1.74l.15-.09a2 2 0 0 0 .73-2.73l-.22-.38a2 2 0 0 0-2.73-.73l-.15.08a2 2 0 0 1-2 0l-.43-.25a2 2 0 0 1-1-1.73V4a2 2 0 0 0-2-2z"/><circle cx="12" cy="12" r="3"/></>} />;
    const EditIcon = (p) => <Icon {...p} path={<><path d="M11 4H4a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2v-7"/><path d="M18.5 2.5a2.121 2.121 0 0 1 3 3L12 15l-4 1 1-4 9.5-9.5z"/></>} />;
    const LogOutIcon = (p) => <Icon {...p} path={<><path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"/><polyline points="16 17 21 12 16 7"/><line x1="21" x2="9" y1="12" y2="12"/></>} />;
    const FilterIcon = (p) => <Icon {...p} path={<polygon points="22 3 2 3 10 12.46 10 19 14 21 14 12.46 22 3"/>} />;
    const ListOrderedIcon = (p) => <Icon {...p} path={<><line x1="10" x2="21" y1="6" y2="6"/><line x1="10" x2="21" y1="12" y2="12"/><line x1="10" x2="21" y1="18" y2="18"/><path d="M4 6h1v4"/><path d="M4 10h2"/><path d="M6 18H4c0-1 2-2 2-3s-1-1.5-2-1"/></>} />;
    const LockIcon = (p) => <Icon {...p} path={<><rect width="18" height="11" x="3" y="11" rx="2" ry="2"/><path d="M7 11V7a5 5 0 0 1 10 0v4"/></>} />;
    const ShieldCheckIcon = (p) => <Icon {...p} path={<><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/><path d="m9 12 2 2 4-4"/></>} />;
    const ClockIcon = (p) => <Icon {...p} path={<><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></>} />;
    const AlertCircleIcon = (p) => <Icon {...p} path={<><circle cx="12" cy="12" r="10"/><line x1="12" x2="12" y1="8" y2="12"/><line x1="12" x2="12.01" y1="16" y2="16"/></>} />;
    const HeartIcon = (p) => <Icon {...p} path={<path d="M19 14c1.49-1.46 3-3.21 3-5.5A5.5 5.5 0 0 0 16.5 3c-1.76 0-3 .5-4.5 2-1.5-1.5-2.74-2-4.5-2A5.5 5.5 0 0 0 2 8.5c0 2.3 1.5 4.05 3 5.5l7 7Z"/>} />;
    const SearchXIcon = (p) => <Icon {...p} path={<><path d="m13.5 8.5-5 5"/><path d="m8.5 8.5 5 5"/><circle cx="11" cy="11" r="8"/><path d="m21 21-4.3-4.3"/></>} />;
    const ShoppingBagIcon = (p) => <Icon {...p} path={<><path d="M6 2 3 6v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2V6l-3-4Z"/><path d="M3 6h18"/><path d="M16 10a4 4 0 0 1-8 0"/></>} />;
    const TagIcon = (p) => <Icon {...p} path={<><path d="M12 2H2v10l9.29 9.29c.94.94 2.48.94 3.42 0l6.58-6.58c.94-.94.94-2.48 0-3.42L12 2Z"/><circle cx="7" cy="7" r=".5" fill="currentColor"/></>} />;
    const MessageCircleIcon = (p) => <Icon {...p} path={<path d="m3 21 1.9-5.7a8.5 8.5 0 1 1 3.8 3.8z"/>} />;
    const AlertTriangleIcon = (p) => <Icon {...p} path={<><path d="m21.73 18-8-14a2 2 0 0 0-3.48 0l-8 14A2 2 0 0 0 4 21h16a2 2 0 0 0 1.73-3Z"/><line x1="12" x2="12" y1="9" y2="13"/><line x1="12" x2="12.01" y1="17" y2="17"/></>} />;

    // ================= MAIN APP COMPONENT =================
    function App() {
      const [user, setUser] = useState(null);
      const [userProfile, setUserProfile] = useState(null);
      const [isAdminAuth, setIsAdminAuth] = useState(false);
      const [currentView, setCurrentView] = useState('home'); 
      
      const [books, setBooks] = useState([]);
      const [orders, setOrders] = useState([]);
      const [cart, setCart] = useState([]);
      const [wishlist, setWishlist] = useState([]);
      const [isDataLoaded, setIsDataLoaded] = useState(false);
      
      const [selectedBook, setSelectedBook] = useState(null);
      const [searchQuery, setSearchQuery] = useState('');
      const [selectedCategory, setSelectedCategory] = useState('All');
      const [isMobileMenuOpen, setIsMobileMenuOpen] = useState(false);
      const [isCartOpen, setIsCartOpen] = useState(false);
      const [toasts, setToasts] = useState([]);

      const [deleteConfirmTarget, setDeleteConfirmTarget] = useState(null);

      useEffect(() => {
        const initAuth = async () => {
          try {
            if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
              await auth.signInWithCustomToken(__initial_auth_token);
            } else {
              await auth.signInAnonymously();
            }
          } catch (error) {
            console.error("Auth Error:", error);
          }
        };
        initAuth();
        
        const unsubscribe = auth.onAuthStateChanged((currentUser) => {
          setUser(currentUser);
        });
        return () => unsubscribe();
      }, []);

      useEffect(() => {
        if (!user) return;

        // 1. Fetch Public Books
        const booksRef = db.collection('artifacts/' + appId + '/public/data/books');
        const unsubBooks = booksRef.onSnapshot((snapshot) => {
          const booksData = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
          setBooks(booksData);
          if (booksData.length === 0) seedInitialBooks();
          setIsDataLoaded(true);
        }, (error) => showToast("Error loading books", "error"));

        // 2. Fetch Public Orders
        const ordersRef = db.collection('artifacts/' + appId + '/public/data/orders');
        const unsubOrders = ordersRef.onSnapshot((snapshot) => {
          const ordersData = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
          setOrders(ordersData.sort((a, b) => b.created_at - a.created_at)); 
        }, (error) => console.error("Orders Error", error));

        // 3. Fetch Private Cart
        const cartRef = db.collection('artifacts/' + appId + '/users/' + user.uid + '/cart');
        const unsubCart = cartRef.onSnapshot((snapshot) => {
          setCart(snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() })));
        });

        // 4. Fetch Private Wishlist
        const wishlistRef = db.collection('artifacts/' + appId + '/users/' + user.uid + '/wishlist');
        const unsubWishlist = wishlistRef.onSnapshot((snapshot) => {
          setWishlist(snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() })));
        });

        // 5. Fetch User Profile
        const profileRef = db.collection('artifacts/' + appId + '/users/' + user.uid + '/profile');
        const unsubProfile = profileRef.onSnapshot((snapshot) => {
          if (!snapshot.empty) setUserProfile(snapshot.docs[0].data());
        });

        return () => { unsubBooks(); unsubOrders(); unsubCart(); unsubWishlist(); unsubProfile(); };
      }, [user]);

      const seedInitialBooks = async () => {
        const booksRef = db.collection('artifacts/' + appId + '/public/data/books');
        for (const book of INITIAL_BOOKS) {
          const discount = Math.round(((book.regular_price - book.selling_price) / book.regular_price) * 100);
          await booksRef.add({ ...book, discount, created_at: Date.now() });
        }
      };

      const showToast = useCallback((message, type = 'success') => {
        const id = Date.now();
        setToasts(prev => [...prev, { id, message, type }]);
        setTimeout(() => setToasts(prev => prev.filter(t => t.id !== id)), 4000);
      }, []);

      const navigateTo = (view, data = null) => {
        window.scrollTo({ top: 0, behavior: 'smooth' });
        setCurrentView(view);
        setIsMobileMenuOpen(false);
        setIsCartOpen(false);
        if (view === 'book') setSelectedBook(data);
      };

      const addToCart = async (book, qty = 1) => {
        if (!user) return;
        if (book.stock < 1) { showToast("Out of stock / স্টক আউট", "error"); return; }
        
        const existingItem = cart.find(item => item.bookId === book.id);
        const newQty = existingItem ? existingItem.qty + qty : qty;
        
        if (newQty > book.stock) {
          showToast(`Only ${book.stock} available / স্টকে নেই`, "error"); return;
        }

        try {
          if (existingItem) {
            await db.doc('artifacts/' + appId + '/users/' + user.uid + '/cart/' + existingItem.id).update({ qty: newQty });
          } else {
            await db.collection('artifacts/' + appId + '/users/' + user.uid + '/cart').add({
              bookId: book.id, title: book.title, author: book.author, selling_price: book.selling_price, cover_url: book.cover_url, qty: qty, added_at: Date.now()
            });
          }
          showToast("Added to Cart / কার্টে যোগ করা হয়েছে");
          setIsCartOpen(true);
        } catch (err) {
          showToast("Error adding to cart", "error");
        }
      };

      const updateCartQty = async (cartItemId, newQty, maxStock) => {
        if (!user) return;
        if (newQty > maxStock) { showToast("Stock limit reached", "error"); return; }
        if (newQty <= 0) { removeFromCart(cartItemId); return; }
        await db.doc('artifacts/' + appId + '/users/' + user.uid + '/cart/' + cartItemId).update({ qty: newQty });
      };

      const removeFromCart = async (cartItemId) => {
        if (!user) return;
        await db.doc('artifacts/' + appId + '/users/' + user.uid + '/cart/' + cartItemId).delete();
      };

      const clearCart = async () => {
        if (!user) return;
        for (const item of cart) {
          await db.doc('artifacts/' + appId + '/users/' + user.uid + '/cart/' + item.id).delete();
        }
      };

      const toggleWishlist = async (book) => {
        if (!user) return;
        const existing = wishlist.find(w => w.bookId === book.id);
        try {
          if (existing) {
            await db.doc('artifacts/' + appId + '/users/' + user.uid + '/wishlist/' + existing.id).delete();
            showToast("Removed from Wishlist");
          } else {
            await db.collection('artifacts/' + appId + '/users/' + user.uid + '/wishlist').add({
              bookId: book.id, title: book.title, author: book.author, selling_price: book.selling_price, cover_url: book.cover_url, added_at: Date.now()
            });
            showToast("Saved to Wishlist");
          }
        } catch (err) {
          showToast("Error updating wishlist", "error");
        }
      };

      const handleConfirmDeleteBook = async () => {
        if (!deleteConfirmTarget) return;
        try {
          await db.doc('artifacts/' + appId + '/public/data/books/' + deleteConfirmTarget.id).delete();
          showToast(`"${deleteConfirmTarget.title}" deleted successfully`, "success");
          
          if (selectedBook && selectedBook.id === deleteConfirmTarget.id) {
            setSelectedBook(null);
            setCurrentView('shop');
          }
        } catch (err) {
          console.error("Delete book error:", err);
          showToast("Failed to delete book from database", "error");
        } finally {
          setDeleteConfirmTarget(null);
        }
      };

      const cartSubtotal = cart.reduce((sum, item) => sum + (item.selling_price * item.qty), 0);
      const deliveryCharge = cartSubtotal > 0 ? 60 : 0;
      const cartGrandTotal = cartSubtotal + deliveryCharge;

      if (!user || !isDataLoaded) {
        return (
          <div className="min-h-screen flex flex-col items-center justify-center bg-[#F8FAFC]">
            <div className="w-16 h-16 border-4 border-emerald-100 border-t-emerald-700 rounded-full animate-spin mb-6"></div>
            <h2 className="text-xl font-bold text-gray-800">DACCA BOOKS</h2>
            <p className="text-emerald-700 font-medium">Loading store data... / স্টোর লোড হচ্ছে...</p>
          </div>
        );
      }

      return (
        <div className="min-h-screen bg-[#F4F7F6] text-gray-800 font-sans flex flex-col relative">
          <Header 
            cartCount={cart.reduce((sum, item) => sum + item.qty, 0)} 
            wishlistCount={wishlist.length}
            navigateTo={navigateTo} 
            isMobileMenuOpen={isMobileMenuOpen} setIsMobileMenuOpen={setIsMobileMenuOpen}
            setIsCartOpen={setIsCartOpen}
            searchQuery={searchQuery} setSearchQuery={setSearchQuery}
          />
          
          <main className="flex-1 w-full max-w-7xl mx-auto pt-24 md:pt-36 px-4 md:px-6 pb-24 md:pb-12">
            {currentView === 'home' && (
              <HomeView books={books} navigateTo={navigateTo} addToCart={addToCart} wishlist={wishlist} toggleWishlist={toggleWishlist} />
            )}
            {currentView === 'shop' && (
              <ShopView 
                books={books} searchQuery={searchQuery} selectedCategory={selectedCategory} setSelectedCategory={setSelectedCategory}
                navigateTo={navigateTo} addToCart={addToCart} wishlist={wishlist} toggleWishlist={toggleWishlist} setSearchQuery={setSearchQuery}
              />
            )}
            {currentView === 'book' && selectedBook && (
              <BookDetailsView book={selectedBook} addToCart={addToCart} navigateTo={navigateTo} books={books} wishlist={wishlist} toggleWishlist={toggleWishlist} />
            )}
            {currentView === 'checkout' && (
              <CheckoutView 
                cart={cart} clearCart={clearCart} cartSubtotal={cartSubtotal} deliveryCharge={deliveryCharge}
                navigateTo={navigateTo} user={user} userProfile={userProfile} showToast={showToast} books={books}
              />
            )}
            {currentView === 'my-account' && (
              <AccountView orders={orders} user={user} userProfile={userProfile} wishlist={wishlist} navigateTo={navigateTo} showToast={showToast} removeFromWishlist={toggleWishlist} />
            )}
            {currentView === 'admin' && (
              <AdminPortal 
                isAdminAuth={isAdminAuth} setIsAdminAuth={setIsAdminAuth} 
                books={books} orders={orders} showToast={showToast}
                onRequestDeleteBook={(book) => setDeleteConfirmTarget(book)}
              />
            )}
          </main>

          {currentView !== 'admin' && (
            <a 
              href={WHATSAPP_LINK} 
              target="_blank" 
              rel="noopener noreferrer"
              className="fixed bottom-20 md:bottom-8 right-4 md:right-8 z-40 bg-[#25D366] text-white p-3.5 md:p-4 rounded-full shadow-lg hover:bg-green-600 hover:scale-110 transition-transform duration-300 flex items-center justify-center group"
              aria-label="Chat with us on WhatsApp"
            >
              <MessageCircleIcon size={28} />
              <span className="hidden md:block absolute right-16 bg-white text-gray-800 text-sm px-3 py-1.5 rounded-lg shadow-md opacity-0 group-hover:opacity-100 transition-opacity whitespace-nowrap pointer-events-none font-bold border border-gray-100">
                Need help? Chat with us!
              </span>
            </a>
          )}

          {deleteConfirmTarget && (
            <div className="fixed inset-0 bg-black/60 z-50 flex items-center justify-center p-4 animate-fade-in backdrop-blur-sm">
              <div className="bg-white rounded-2xl p-6 max-w-md w-full shadow-2xl border border-gray-100 text-center">
                <div className="w-14 h-14 bg-red-100 text-red-600 rounded-full flex items-center justify-center mx-auto mb-4">
                  <AlertTriangleIcon size={28} />
                </div>
                <h3 className="text-xl font-extrabold text-gray-900 mb-2">Delete Book Entry?</h3>
                <p className="text-sm text-gray-600 mb-6">
                  Are you sure you want to remove <span className="font-bold text-gray-900">"{deleteConfirmTarget.title}"</span>? This action cannot be undone.
                </p>
                <div className="flex gap-3">
                  <button 
                    onClick={() => setDeleteConfirmTarget(null)} 
                    className="flex-1 py-2.5 rounded-xl border border-gray-300 font-bold text-gray-700 hover:bg-gray-50 transition"
                  >
                    Cancel
                  </button>
                  <button 
                    onClick={handleConfirmDeleteBook} 
                    className="flex-1 py-2.5 rounded-xl bg-red-600 text-white font-bold hover:bg-red-700 transition shadow"
                  >
                    Delete Book
                  </button>
                </div>
              </div>
            </div>
          )}

          <Footer navigateTo={navigateTo} />
          
          <CartDrawer 
            isOpen={isCartOpen} close={() => setIsCartOpen(false)} cart={cart} books={books}
            updateCartQty={updateCartQty} removeFromCart={removeFromCart} cartSubtotal={cartSubtotal} 
            deliveryCharge={deliveryCharge} cartGrandTotal={cartGrandTotal} navigateTo={navigateTo}
          />

          <MobileBottomNav navigateTo={navigateTo} currentView={currentView} setIsCartOpen={setIsCartOpen} cartCount={cart.length} />
          <ToastContainer toasts={toasts} />
        </div>
      );
    }

    // ================= HEADER COMPONENT =================
    function Header({ cartCount, wishlistCount, navigateTo, isMobileMenuOpen, setIsMobileMenuOpen, setIsCartOpen, searchQuery, setSearchQuery }) {
      const [localSearch, setLocalSearch] = useState(searchQuery);
      useEffect(() => { setLocalSearch(searchQuery); }, [searchQuery]);
      const handleSearch = (e) => {
        e.preventDefault();
        setSearchQuery(localSearch);
        if(localSearch.trim() !== '') navigateTo('shop');
      };

      return (
        <header className="fixed top-0 left-0 w-full bg-white shadow-sm z-40">
          <div className="bg-[#0f5132] text-emerald-50 text-xs py-2 text-center px-4 hidden md:flex justify-between items-center max-w-7xl mx-auto">
            <span className="flex items-center gap-2"><ShieldCheckIcon size={14}/> নিরাপদ কেনাকাটা (Secure Shopping)</span>
            <span className="font-semibold tracking-wider">“পাঠের জন্য, পাঠকের জন্য” | DACCA BOOKS</span>
            <span className="flex items-center gap-2"><ClockIcon size={14}/> দ্রুত ডেলিভারি (Fast Delivery)</span>
          </div>
          
          <div className="max-w-7xl mx-auto px-4 py-3 md:py-4 flex items-center justify-between gap-4 md:gap-8">
            <div className="flex items-center gap-3">
              <button className="md:hidden text-gray-700 hover:text-emerald-700" onClick={() => setIsMobileMenuOpen(!isMobileMenuOpen)}>
                {isMobileMenuOpen ? <XIcon size={26} /> : <MenuIcon size={26} />}
              </button>
              <div className="cursor-pointer flex items-center gap-2" onClick={() => navigateTo('home')}>
                <div className="bg-emerald-700 text-white p-1.5 rounded hidden md:block"><BookOpenIcon size={24} strokeWidth={2.5} /></div>
                <h1 className="text-xl md:text-2xl font-black text-gray-900 tracking-tight">DACCA<span className="text-emerald-700">BOOKS</span></h1>
              </div>
            </div>

            <form onSubmit={handleSearch} className="hidden md:flex flex-1 max-w-3xl relative">
              <input 
                type="text" placeholder="বই, লেখক বা প্রকাশনী খুঁজুন (Search books, authors...)" 
                className="w-full pl-5 pr-14 py-2.5 rounded-full border-2 border-gray-200 bg-gray-50 focus:bg-white focus:border-emerald-600 outline-none transition-colors text-sm font-medium"
                value={localSearch} onChange={(e) => setLocalSearch(e.target.value)}
              />
              <button type="submit" className="absolute right-1.5 top-1.5 bottom-1.5 bg-emerald-700 text-white px-5 rounded-full hover:bg-emerald-800 transition flex items-center justify-center">
                <SearchIcon size={18} strokeWidth={2.5} />
              </button>
            </form>

            <div className="hidden md:flex items-center gap-6">
              <button onClick={() => navigateTo('my-account')} className="flex flex-col items-center text-gray-600 hover:text-emerald-700 transition relative">
                <HeartIcon size={22} />
                {wishlistCount > 0 && <span className="absolute -top-1.5 -right-2 bg-pink-500 text-white text-[9px] font-bold w-4 h-4 rounded-full flex items-center justify-center">{wishlistCount}</span>}
                <span className="text-[10px] font-bold mt-1 uppercase">Wishlist</span>
              </button>
              <button onClick={() => navigateTo('my-account')} className="flex flex-col items-center text-gray-600 hover:text-emerald-700 transition">
                <UserIcon size={22} />
                <span className="text-[10px] font-bold mt-1 uppercase">Profile</span>
              </button>
              <button onClick={() => setIsCartOpen(true)} className="flex flex-col items-center text-emerald-700 relative group">
                <div className="relative bg-emerald-50 p-2 rounded-full group-hover:bg-emerald-100 transition">
                  <ShoppingCartIcon size={20} />
                  {cartCount > 0 && <span className="absolute -top-1 -right-1 bg-orange-500 text-white text-[10px] font-bold w-5 h-5 flex items-center justify-center rounded-full border-2 border-white shadow-sm">{cartCount}</span>}
                </div>
              </button>
            </div>
          </div>

          <div className="md:hidden px-4 pb-3">
            <form onSubmit={handleSearch} className="flex relative">
              <input 
                type="text" placeholder="বই খুঁজুন (Search)..." 
                className="w-full pl-4 pr-12 py-2 rounded-lg border-2 border-gray-200 bg-gray-50 focus:outline-none focus:border-emerald-600 text-sm"
                value={localSearch} onChange={(e) => setLocalSearch(e.target.value)}
              />
              <button type="submit" className="absolute right-0 top-0 bottom-0 px-4 text-emerald-700"><SearchIcon size={20} /></button>
            </form>
          </div>

          <nav className="hidden md:block bg-white border-t border-gray-100 shadow-sm">
            <div className="max-w-7xl mx-auto px-4 flex items-center gap-8 py-3">
              <div className="font-bold text-gray-800 flex items-center gap-2 border-r pr-6 border-gray-200"><GridIcon size={18} className="text-emerald-600"/> Categories</div>
              {['উপন্যাস (Fiction)', 'ইসলামিক (Islamic)', 'ইতিহাস (History)', 'আত্মউন্নয়ন (Self-Help)'].map(item => (
                <button key={item} onClick={() => { setSearchQuery(item.split(' ')[0]); navigateTo('shop'); }} className="text-gray-600 text-sm font-medium hover:text-emerald-700 transition">{item}</button>
              ))}
              <button onClick={() => { setSearchQuery(''); navigateTo('shop'); }} className="text-emerald-700 text-sm font-bold ml-auto flex items-center gap-1">All Books &rarr;</button>
            </div>
          </nav>

          {isMobileMenuOpen && (
            <div className="md:hidden absolute top-full left-0 w-full bg-white shadow-xl py-2 z-50 border-t">
              {CATEGORIES.slice(0, 6).map(item => (
                <button key={item} onClick={() => { setSearchQuery(item.split(' ')[0]); navigateTo('shop'); }} className="block w-full text-left px-6 py-3 border-b border-gray-50 text-gray-700 font-medium">{item}</button>
              ))}
              <button onClick={() => navigateTo('shop')} className="block w-full text-left px-6 py-4 text-emerald-700 font-bold bg-emerald-50">Browse All Books</button>
            </div>
          )}
        </header>
      );
    }

    // ================= HOME VIEW =================
    function HomeView({ books, navigateTo, addToCart, wishlist, toggleWishlist }) {
      const popularBooks = useMemo(() => [...books].sort((a,b) => b.rating - a.rating).slice(0, 10), [books]);
      const newArrivals = useMemo(() => [...books].sort((a,b) => b.created_at - a.created_at).slice(0, 5), [books]);

      return (
        <div className="space-y-12 animate-fade-in">
          <section className="bg-[#0f5132] rounded-2xl overflow-hidden flex flex-col md:flex-row items-center justify-between p-8 md:p-14 relative shadow-xl">
            <div className="absolute inset-0 opacity-10 bg-[radial-gradient(circle_at_center,_var(--tw-gradient-stops))] from-white via-transparent to-transparent"></div>
            <div className="md:w-1/2 space-y-6 z-10 text-center md:text-left">
              <div className="inline-block bg-orange-500 text-white text-xs font-extrabold px-3 py-1.5 rounded-full uppercase tracking-wider">Book Fair Offers</div>
              <h2 className="text-3xl md:text-5xl font-black text-white leading-tight">
                আপনার পছন্দের বই <br/> <span className="text-emerald-300">কিনুন সেরা দামে।</span>
              </h2>
              <p className="text-emerald-50 font-medium opacity-90 max-w-md mx-auto md:mx-0">Original prints, fast delivery, and secure payments across Bangladesh.</p>
              <div className="flex gap-4 justify-center md:justify-start pt-2">
                <button onClick={() => navigateTo('shop')} className="bg-white text-[#0f5132] px-8 py-3 rounded-full font-bold hover:bg-gray-100 transition shadow-lg">Shop Now</button>
              </div>
            </div>
            <div className="md:w-1/2 mt-10 md:mt-0 relative flex justify-center perspective-1000">
               <div className="relative w-48 h-64 md:w-64 md:h-80 bg-gradient-to-tr from-orange-400 to-orange-300 rounded-r-xl rounded-l-sm shadow-2xl transform rotate-12 z-20 border-l-8 border-gray-100 flex items-center justify-center">
                 <BookOpenIcon size={64} className="text-orange-100 opacity-50"/>
               </div>
               <div className="absolute top-8 left-8 md:top-12 md:left-20 w-48 h-64 md:w-64 md:h-80 bg-gradient-to-tr from-emerald-600 to-emerald-500 rounded-r-xl rounded-l-sm shadow-xl transform -rotate-6 z-10 border-l-8 border-gray-200"></div>
            </div>
          </section>

          <section>
            <SectionHeader title="জনপ্রিয় বই (Trending Books)" onAction={() => navigateTo('shop')} />
            <div className="grid grid-cols-2 md:grid-cols-5 gap-4 md:gap-6">
              {popularBooks.map(book => <BookCard key={book.id} book={book} navigateTo={navigateTo} addToCart={addToCart} wishlist={wishlist} toggleWishlist={toggleWishlist} />)}
            </div>
          </section>
          
          <section>
            <SectionHeader title="নতুন কালেকশন (New Arrivals)" onAction={() => navigateTo('shop')} />
            <div className="grid grid-cols-2 md:grid-cols-5 gap-4 md:gap-6">
              {newArrivals.map(book => <BookCard key={book.id} book={book} navigateTo={navigateTo} addToCart={addToCart} wishlist={wishlist} toggleWishlist={toggleWishlist} />)}
            </div>
          </section>
        </div>
      );
    }

    // ================= SHOP VIEW =================
    function ShopView({ books, searchQuery, selectedCategory, setSelectedCategory, navigateTo, addToCart, wishlist, toggleWishlist, setSearchQuery }) {
      const [sortOrder, setSortOrder] = useState('popular');
      const filteredBooks = useMemo(() => {
        let result = books;
        if (searchQuery) {
          const q = searchQuery.toLowerCase();
          result = result.filter(b => b.title.toLowerCase().includes(q) || b.author.toLowerCase().includes(q) || b.category.toLowerCase().includes(q));
        }
        if (selectedCategory !== 'All') result = result.filter(b => b.category === selectedCategory);
        if (sortOrder === 'price_low') result = result.sort((a,b) => a.selling_price - b.selling_price);
        else if (sortOrder === 'price_high') result = result.sort((a,b) => b.selling_price - a.selling_price);
        else if (sortOrder === 'newest') result = result.sort((a,b) => b.created_at - a.created_at);
        return result;
      }, [books, searchQuery, selectedCategory, sortOrder]);

      const clearFilters = () => { setSearchQuery(''); setSelectedCategory('All'); setSortOrder('popular'); };

      return (
        <div className="flex flex-col md:flex-row gap-8">
          <aside className="hidden md:block w-64 flex-shrink-0">
            <div className="bg-white p-6 rounded-xl border border-gray-200 shadow-sm sticky top-28">
              <div className="flex justify-between items-center mb-6 border-b pb-3">
                 <h3 className="font-bold text-lg flex items-center gap-2"><FilterIcon size={18}/> Filters</h3>
                 {(searchQuery || selectedCategory !== 'All') && <button onClick={clearFilters} className="text-xs text-red-500 hover:underline">Clear</button>}
              </div>
              <h4 className="font-semibold text-gray-900 mb-4 text-sm">Categories</h4>
              <ul className="space-y-3 max-h-[60vh] overflow-y-auto custom-scrollbar">
                <li><button onClick={() => setSelectedCategory('All')} className={`text-sm w-full text-left flex items-center gap-2 ${selectedCategory === 'All' ? 'text-emerald-700 font-bold' : 'text-gray-600 hover:text-emerald-600'}`}><div className={`w-1.5 h-1.5 rounded-full ${selectedCategory === 'All' ? 'bg-emerald-600' : 'bg-gray-300'}`}></div> All</button></li>
                {CATEGORIES.map(cat => <li key={cat}><button onClick={() => setSelectedCategory(cat)} className={`text-sm w-full text-left flex items-center gap-2 ${selectedCategory === cat ? 'text-emerald-700 font-bold' : 'text-gray-600 hover:text-emerald-600'}`}><div className={`w-1.5 h-1.5 rounded-full ${selectedCategory === cat ? 'bg-emerald-600' : 'bg-transparent border border-gray-300'}`}></div> {cat}</button></li>)}
              </ul>
            </div>
          </aside>

          <div className="flex-1">
            <div className="flex flex-col md:flex-row justify-between items-start md:items-center mb-6 gap-4 bg-white p-4 rounded-xl border border-gray-200 shadow-sm">
              <div className="text-sm text-gray-600 font-medium">Found <span className="font-bold text-gray-900">{filteredBooks.length}</span> books {searchQuery && <span> for "<span className="text-emerald-700">{searchQuery}</span>"</span>}</div>
              <div className="flex gap-3 w-full md:w-auto">
                 <select className="md:hidden flex-1 border border-gray-300 rounded-lg px-3 py-2 text-sm focus:border-emerald-500 outline-none" value={selectedCategory} onChange={(e) => setSelectedCategory(e.target.value)}><option value="All">All Categories</option>{CATEGORIES.map(c => <option key={c} value={c}>{c}</option>)}</select>
                <select className="flex-1 md:w-auto border border-gray-300 rounded-lg px-4 py-2 text-sm focus:border-emerald-500 outline-none bg-gray-50 font-medium" value={sortOrder} onChange={(e) => setSortOrder(e.target.value)}><option value="popular">Popular / জনপ্রিয়</option><option value="newest">Newest / নতুন</option><option value="price_low">Price: Low-High</option><option value="price_high">Price: High-Low</option></select>
              </div>
            </div>
            {filteredBooks.length > 0 ? (
              <div className="grid grid-cols-2 md:grid-cols-4 gap-4 md:gap-6">{filteredBooks.map(book => <BookCard key={book.id} book={book} navigateTo={navigateTo} addToCart={addToCart} wishlist={wishlist} toggleWishlist={toggleWishlist} />)}</div>
            ) : (
              <div className="text-center py-20 bg-white rounded-xl border border-gray-200 shadow-sm"><SearchXIcon size={64} className="mx-auto text-gray-300 mb-4" /><h3 className="text-xl font-bold text-gray-800">No books found</h3><p className="text-gray-500 mt-2 text-sm">Try adjusting your filters or search terms.</p><button onClick={clearFilters} className="mt-4 px-6 py-2 bg-emerald-50 text-emerald-700 rounded-full font-bold hover:bg-emerald-100">Clear Filters</button></div>
            )}
          </div>
        </div>
      );
    }

    // ================= BOOK DETAILS VIEW =================
    function BookDetailsView({ book, addToCart, navigateTo, books, wishlist, toggleWishlist }) {
      const [qty, setQty] = useState(1);
      const relatedBooks = useMemo(() => books.filter(b => b.category === book.category && b.id !== book.id).slice(0, 5), [books, book]);
      const isWishlisted = wishlist.some(w => w.bookId === book.id);

      return (
        <div className="animate-fade-in max-w-5xl mx-auto">
          <div className="flex items-center gap-2 text-xs text-gray-500 mb-4 font-medium"><button onClick={() => navigateTo('home')} className="hover:text-emerald-700">Home</button> <ChevronRightIcon size={12}/><button onClick={() => navigateTo('shop')} className="hover:text-emerald-700">{book.category}</button> <ChevronRightIcon size={12}/><span className="text-gray-800">{book.title}</span></div>
          <div className="bg-white rounded-2xl shadow-sm border border-gray-200 p-6 md:p-10 mb-12">
            <div className="flex flex-col md:flex-row gap-8 md:gap-12">
              <div className="md:w-5/12">
                <div className="bg-gray-50 p-6 md:p-8 rounded-xl flex justify-center border border-gray-100 relative group">
                  <button onClick={() => toggleWishlist(book)} className="absolute top-4 right-4 bg-white p-2 rounded-full shadow-md z-10 hover:scale-110 transition"><HeartIcon size={20} className={isWishlisted ? "fill-pink-500 text-pink-500" : "text-gray-400"} /></button>
                  <img src={book.cover_url} alt={book.title} className="w-56 md:w-full max-w-[280px] object-cover rounded-md shadow-2xl" onError={(e) => { e.target.src = "https://via.placeholder.com/300x450?text=No+Cover"; }}/>
                </div>
              </div>
              <div className="md:w-7/12 flex flex-col justify-between">
                <div>
                  <h1 className="text-2xl md:text-4xl font-black text-gray-900 mb-2">{book.title}</h1>
                  <p className="text-lg text-emerald-700 font-bold mb-4">By {book.author}</p>
                  <div className="flex items-center gap-3 mb-6 text-sm">
                    <span className="flex items-center text-orange-400 font-bold bg-orange-50 px-2 py-1 rounded"><StarIcon size={14} fill="currentColor" className="mr-1"/> {book.rating || 5}.0</span>
                    <span className="px-3 py-1 bg-gray-100 rounded-full font-medium text-gray-700">{book.category}</span>
                    <span className={`px-3 py-1 rounded-full font-bold border ${book.stock > 0 ? 'bg-green-50 text-green-700 border-green-200' : 'bg-red-50 text-red-700 border-red-200'}`}>{book.stock > 0 ? `In Stock (${book.stock})` : 'Out of Stock'}</span>
                  </div>
                  <div className="flex items-end gap-4 mb-8">
                    <span className="text-4xl font-black text-gray-900">৳{book.selling_price}</span>
                    {book.regular_price > book.selling_price && <span className="text-lg text-gray-400 line-through mb-1 font-medium">৳{book.regular_price}</span>}
                  </div>
                  <div className="grid grid-cols-2 gap-y-4 text-sm mb-8 bg-gray-50 border border-gray-100 rounded-xl p-4">
                    <div><span className="text-gray-500 block text-xs uppercase">Publisher</span> <span className="font-bold text-gray-900">{book.publisher || 'N/A'}</span></div>
                    <div><span className="text-gray-500 block text-xs uppercase">Language</span> <span className="font-bold text-gray-900">{book.language || 'Bengali'}</span></div>
                    <div><span className="text-gray-500 block text-xs uppercase">Pages</span> <span className="font-bold text-gray-900">{book.pages || 'N/A'}</span></div>
                  </div>
                </div>
                <div className="flex flex-col sm:flex-row gap-4">
                  <div className="flex items-center border-2 border-gray-200 rounded-lg bg-white h-12 sm:w-32">
                    <button onClick={() => setQty(Math.max(1, qty - 1))} className="flex-1 flex justify-center items-center h-full text-gray-600"><MinusIcon size={18}/></button>
                    <span className="w-10 text-center font-bold">{qty}</span>
                    <button onClick={() => setQty(qty + 1)} className="flex-1 flex justify-center items-center h-full text-gray-600" disabled={book.stock <= 0}><PlusIcon size={18}/></button>
                  </div>
                  <button onClick={() => addToCart(book, qty)} disabled={book.stock <= 0} className={`flex-1 h-12 flex items-center justify-center gap-2 rounded-lg font-bold transition-all ${book.stock > 0 ? 'bg-orange-500 hover:bg-orange-600 text-white shadow-md' : 'bg-gray-200 text-gray-400 cursor-not-allowed'}`}><ShoppingCartIcon size={20}/> {book.stock > 0 ? 'Add to Cart / কার্টে যোগ করুন' : 'Stock Out'}</button>
                </div>
              </div>
            </div>
          </div>
          <div className="bg-white rounded-2xl shadow-sm border border-gray-200 p-6 md:p-8 mb-12">
            <h3 className="text-xl font-bold mb-4 border-b pb-3 text-gray-900 flex items-center gap-2"><BookOpenIcon className="text-emerald-600"/> Description</h3>
            <p className="text-gray-600 leading-relaxed whitespace-pre-line">{book.description}</p>
          </div>
          {relatedBooks.length > 0 && <div><SectionHeader title="Related Books" /><div className="grid grid-cols-2 md:grid-cols-5 gap-4">{relatedBooks.map(rb => <BookCard key={rb.id} book={rb} navigateTo={navigateTo} addToCart={addToCart} wishlist={wishlist} toggleWishlist={toggleWishlist} />)}</div></div>}
        </div>
      );
    }

    // ================= CHECKOUT VIEW =================
    function CheckoutView({ cart, clearCart, cartSubtotal, deliveryCharge, navigateTo, user, userProfile, showToast, books }) {
      const [formData, setFormData] = useState({ name: userProfile?.name || '', phone: userProfile?.phone || '', address: userProfile?.address || '', district: 'Dhaka', area: '' });
      const [loading, setLoading] = useState(false);
      const [successOrderId, setSuccessOrderId] = useState(null);
      
      const [couponCode, setCouponCode] = useState('');
      const [appliedCoupon, setAppliedCoupon] = useState(null);
      const validCoupons = ['DB10', 'AKIB10', 'A10', 'BUP10'];

      if (cart.length === 0 && !successOrderId) { navigateTo('home'); return null; }

      const handleApplyCoupon = (e) => {
        e.preventDefault();
        const upperCode = couponCode.trim().toUpperCase();
        if (validCoupons.includes(upperCode)) {
          setAppliedCoupon({ code: upperCode, discountPercent: 10 });
          showToast(`Coupon ${upperCode} applied! 10% extra discount.`, 'success');
        } else {
          setAppliedCoupon(null);
          showToast("Invalid coupon code.", "error");
        }
      };

      const removeCoupon = () => {
        setAppliedCoupon(null);
        setCouponCode('');
        showToast("Coupon removed.");
      };

      const extraDiscountAmount = appliedCoupon ? Math.round(cartSubtotal * (appliedCoupon.discountPercent / 100)) : 0;
      const finalGrandTotal = cartSubtotal - extraDiscountAmount + deliveryCharge;

      const handleSubmit = async (e) => {
        e.preventDefault();
        if(formData.phone.length < 11) { showToast("Invalid phone number", "error"); return; }
        
        for (let item of cart) {
          const realBook = books.find(b => b.id === item.bookId);
          if (!realBook || realBook.stock < item.qty) { showToast(`Sorry, "${item.title}" is out of stock.`, "error"); return; }
        }

        setLoading(true);
        try {
          const newOrder = {
            customerId: user.uid, customerInfo: formData, items: cart,
            subtotal: cartSubtotal, 
            couponUsed: appliedCoupon ? appliedCoupon.code : null,
            discountAmount: extraDiscountAmount,
            deliveryCharge: deliveryCharge,
            totalAmount: finalGrandTotal, 
            paymentMethod: 'Cash on Delivery',
            status: 'Pending', created_at: Date.now()
          };
          const docRef = await db.collection('artifacts/' + appId + '/public/data/orders').add(newOrder);
          
          for (let item of cart) {
             const realBook = books.find(b => b.id === item.bookId);
             if (realBook) await db.doc('artifacts/' + appId + '/public/data/books/' + realBook.id).update({ stock: realBook.stock - item.qty });
          }

          await clearCart();
          if (!userProfile) await db.doc('artifacts/' + appId + '/users/' + user.uid + '/profile').set({ name: formData.name, phone: formData.phone, address: formData.address, created_at: Date.now() }, {merge: true});

          setSuccessOrderId(docRef.id);
          showToast("Order Placed Successfully!");
          window.scrollTo({ top: 0, behavior: 'smooth' });
        } catch (error) { showToast("Failed to process order", "error"); } finally { setLoading(false); }
      };

      if (successOrderId) {
        return (
          <div className="max-w-2xl mx-auto bg-white rounded-2xl shadow-sm border border-gray-100 p-8 md:p-12 text-center mt-6 md:mt-10 animate-fade-in">
            <CheckCircleIcon size={72} className="text-green-500 mx-auto mb-6" />
            <h2 className="text-3xl font-black text-gray-900 mb-3">Order Confirmed!</h2>
            <p className="text-gray-600 mb-8 text-lg">Your order <span className="font-mono font-bold bg-gray-100 px-2 py-1 rounded">#{successOrderId.substring(0,8).toUpperCase()}</span> has been successfully placed.</p>
            
            <div className="flex flex-col sm:flex-row gap-4 justify-center">
                <button onClick={() => navigateTo('home')} className="bg-[#0f5132] text-white px-8 py-3 rounded-full font-bold hover:bg-emerald-900 transition">Continue Shopping</button>
                <a 
                  href={WHATSAPP_LINK} 
                  target="_blank" 
                  rel="noopener noreferrer" 
                  className="bg-green-50 text-green-700 px-8 py-3 rounded-full font-bold hover:bg-green-100 transition flex items-center justify-center gap-2 border border-green-200"
                >
                   <MessageCircleIcon size={20} />
                   Contact Support
                </a>
            </div>
          </div>
        );
      }

      return (
        <div className="flex flex-col lg:flex-row gap-8 max-w-5xl mx-auto animate-fade-in">
          <div className="lg:w-2/3">
             <div className="bg-white p-6 md:p-8 rounded-2xl shadow-sm border border-gray-200 mb-6">
              <h2 className="text-xl font-black text-gray-900 mb-6 border-b pb-4">Shipping Information (ডেলিভারি তথ্য)</h2>
              <form id="checkout-form" onSubmit={handleSubmit} className="space-y-4">
                <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
                  <div><label className="block text-sm font-bold text-gray-700 mb-1">Full Name *</label><input required type="text" className="w-full border border-gray-300 rounded-lg px-4 py-2.5 focus:border-emerald-500 outline-none bg-gray-50 focus:bg-white" value={formData.name} onChange={e => setFormData({...formData, name: e.target.value})}/></div>
                  <div><label className="block text-sm font-bold text-gray-700 mb-1">Mobile Number *</label><input required type="tel" className="w-full border border-gray-300 rounded-lg px-4 py-2.5 focus:border-emerald-500 outline-none bg-gray-50 focus:bg-white" value={formData.phone} onChange={e => setFormData({...formData, phone: e.target.value})}/></div>
                </div>
                <div><label className="block text-sm font-bold text-gray-700 mb-1">Full Address *</label><textarea required rows="2" className="w-full border border-gray-300 rounded-lg px-4 py-2.5 focus:border-emerald-500 outline-none bg-gray-50 focus:bg-white" placeholder="House, Road, Local Area" value={formData.address} onChange={e => setFormData({...formData, address: e.target.value})}></textarea></div>
                <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
                  <div><label className="block text-sm font-bold text-gray-700 mb-1">District</label><select className="w-full border border-gray-300 rounded-lg px-4 py-2.5 outline-none bg-gray-50" value={formData.district} onChange={e => setFormData({...formData, district: e.target.value})}>{['Dhaka', 'Chattogram', 'Sylhet', 'Rajshahi', 'Khulna'].map(d => <option key={d} value={d}>{d}</option>)}</select></div>
                  <div><label className="block text-sm font-bold text-gray-700 mb-1">Area/Thana *</label><input required type="text" className="w-full border border-gray-300 rounded-lg px-4 py-2.5 focus:border-emerald-500 outline-none bg-gray-50" value={formData.area} onChange={e => setFormData({...formData, area: e.target.value})}/></div>
                </div>
              </form>
            </div>
            <div className="bg-white p-6 rounded-2xl shadow-sm border border-gray-200">
               <h3 className="text-lg font-black text-gray-900 mb-4">Payment Method</h3>
               <div className="border-2 border-emerald-500 bg-emerald-50 p-4 rounded-xl flex items-center gap-3"><div className="w-4 h-4 rounded-full border-4 border-emerald-600 bg-white"></div><span className="font-bold text-emerald-900">Cash on Delivery (COD)</span></div>
            </div>
          </div>

          <div className="lg:w-1/3">
            <div className="bg-white rounded-2xl shadow-sm border border-gray-200 p-6 sticky top-24">
              <h3 className="text-lg font-black text-gray-900 mb-4 border-b pb-3">Order Summary</h3>
              <div className="space-y-3 mb-6 max-h-40 overflow-y-auto custom-scrollbar">
                {cart.map(item => (
                  <div key={item.id} className="flex justify-between text-sm font-medium"><span className="text-gray-700 truncate pr-2"><span className="text-gray-400">{item.qty}x</span> {item.title}</span><span className="text-gray-900">৳{item.selling_price * item.qty}</span></div>
                ))}
              </div>
              
              <div className="mb-6 p-4 bg-gray-50 border border-gray-200 rounded-xl">
                 <h4 className="text-sm font-bold text-gray-800 mb-2 flex items-center gap-2"><TagIcon size={16}/> Have a Coupon?</h4>
                 {!appliedCoupon ? (
                   <form onSubmit={handleApplyCoupon} className="flex gap-2">
                     <input type="text" placeholder="e.g. DB10" className="flex-1 border border-gray-300 rounded-md px-3 py-2 text-sm uppercase outline-none focus:border-emerald-500 font-bold bg-white" value={couponCode} onChange={(e)=>setCouponCode(e.target.value)}/>
                     <button type="submit" className="bg-[#0f5132] text-white px-4 py-2 rounded-md font-bold text-sm hover:bg-emerald-900 transition shadow">Apply</button>
                   </form>
                 ) : (
                   <div className="flex justify-between items-center bg-emerald-100 text-emerald-800 px-3 py-2 rounded-md border border-emerald-200">
                     <span className="font-bold text-sm">Valid: {appliedCoupon.code} (-10%)</span>
                     <button type="button" onClick={removeCoupon} className="text-emerald-700 hover:text-red-600"><XIcon size={16}/></button>
                   </div>
                 )}
              </div>

              <div className="border-t border-gray-100 pt-4 space-y-2 text-sm">
                 <div className="flex justify-between"><span className="text-gray-600">Subtotal</span><span className="font-bold">৳{cartSubtotal}</span></div>
                 {appliedCoupon && (
                   <div className="flex justify-between text-emerald-600"><span className="font-bold">Discount ({appliedCoupon.code})</span><span className="font-bold">- ৳{extraDiscountAmount}</span></div>
                 )}
                 <div className="flex justify-between"><span className="text-gray-600">Delivery</span><span className="font-bold">৳{deliveryCharge}</span></div>
              </div>
              <div className="border-t-2 border-gray-900 mt-4 pt-4 flex justify-between items-center">
                <span className="font-black text-lg">Total</span>
                <span className="font-black text-orange-600 text-2xl">৳{finalGrandTotal}</span>
              </div>
              <button type="submit" form="checkout-form" disabled={loading} className={`w-full mt-6 text-white font-bold py-3.5 rounded-lg transition-all flex items-center justify-center gap-2 ${loading ? 'bg-gray-400 cursor-not-allowed' : 'bg-[#0f5132] hover:bg-emerald-900 shadow-md'}`}>
                {loading ? 'Processing...' : 'Confirm Order'}
              </button>
            </div>
          </div>
        </div>
      );
    }

    // ================= ACCOUNT VIEW =================
    function AccountView({ orders, user, userProfile, wishlist, navigateTo, showToast, removeFromWishlist }) {
      const [activeTab, setActiveTab] = useState('orders');
      const myOrders = useMemo(() => orders.filter(o => o.customerId === user?.uid), [orders, user]);
      const [isEditingProfile, setIsEditingProfile] = useState(!userProfile);
      const [profileData, setProfileData] = useState({ name: userProfile?.name || '', phone: userProfile?.phone || '', address: userProfile?.address || '' });

      const saveProfile = async (e) => {
        e.preventDefault();
        try {
          await db.doc('artifacts/' + appId + '/users/' + user.uid + '/profile').set({ ...profileData, updated_at: Date.now() }, {merge: true});
          showToast("Profile Updated");
          setIsEditingProfile(false);
        } catch (err) { showToast("Error saving profile", "error"); }
      };

      return (
        <div className="max-w-5xl mx-auto flex flex-col md:flex-row gap-8 animate-fade-in">
          <div className="md:w-1/4">
            <div className="bg-white rounded-2xl shadow-sm border border-gray-200 overflow-hidden">
               <div className="p-6 bg-[#0f5132] text-center text-white">
                  <div className="w-16 h-16 bg-white/20 rounded-full flex items-center justify-center mx-auto mb-3"><UserIcon size={32}/></div>
                  <h3 className="font-bold">{userProfile?.name || "Customer"}</h3>
                  <p className="text-xs text-emerald-200 mt-1">ID: {user?.uid.substring(0,6)}</p>
               </div>
               <nav className="p-2 space-y-1">
                 <button onClick={() => setActiveTab('orders')} className={`w-full text-left px-4 py-3 rounded-lg flex items-center gap-3 text-sm font-bold ${activeTab === 'orders' ? 'bg-emerald-50 text-emerald-700' : 'text-gray-600 hover:bg-gray-50'}`}><PackageIcon size={18}/> My Orders</button>
                 <button onClick={() => setActiveTab('wishlist')} className={`w-full text-left px-4 py-3 rounded-lg flex items-center gap-3 text-sm font-bold ${activeTab === 'wishlist' ? 'bg-emerald-50 text-emerald-700' : 'text-gray-600 hover:bg-gray-50'}`}><HeartIcon size={18}/> Wishlist {wishlist.length > 0 && <span className="ml-auto bg-gray-200 px-2 py-0.5 rounded-full text-xs">{wishlist.length}</span>}</button>
                 <button onClick={() => setActiveTab('profile')} className={`w-full text-left px-4 py-3 rounded-lg flex items-center gap-3 text-sm font-bold ${activeTab === 'profile' ? 'bg-emerald-50 text-emerald-700' : 'text-gray-600 hover:bg-gray-50'}`}><SettingsIcon size={18}/> Profile Settings</button>
               </nav>
            </div>
          </div>

          <div className="md:w-3/4">
            <div className="bg-white rounded-2xl shadow-sm border border-gray-200 p-6 md:p-8">
              {activeTab === 'orders' && (
                <div>
                  <h3 className="text-xl font-black mb-6 border-b pb-2">Order History</h3>
                  {myOrders.length === 0 ? (
                    <div className="text-center py-10 text-gray-500"><PackageIcon size={48} className="mx-auto mb-3 opacity-20"/> <p>No orders found.</p></div>
                  ) : (
                    <div className="space-y-4">
                      {myOrders.map(order => (
                        <div key={order.id} className="border border-gray-200 rounded-xl p-5 flex flex-col md:flex-row justify-between gap-4">
                          <div>
                            <div className="flex items-center gap-2 mb-2"><span className="font-black text-gray-900">#{order.id.substring(0,8).toUpperCase()}</span> <span className="text-xs text-gray-500">{new Date(order.created_at).toLocaleDateString()}</span></div>
                            <div className="text-sm text-gray-600 space-y-1">{order.items.map(i => <div key={i.bookId}>{i.qty}x {i.title}</div>)}</div>
                            {order.couponUsed && <div className="mt-2 text-xs font-bold text-emerald-600 flex items-center gap-1"><TagIcon size={12}/> Coupon {order.couponUsed} Applied</div>}
                          </div>
                          <div className="text-right flex flex-col justify-between">
                             <StatusBadge status={order.status} />
                             <span className="font-bold mt-2 text-lg">৳{order.totalAmount}</span>
                          </div>
                        </div>
                      ))}
                    </div>
                  )}
                </div>
              )}
              {activeTab === 'wishlist' && (
                <div>
                  <h3 className="text-xl font-black mb-6 border-b pb-2">My Wishlist</h3>
                  {wishlist.length === 0 ? (
                    <div className="text-center py-10 text-gray-500"><HeartIcon size={48} className="mx-auto mb-3 opacity-20"/> <p>Your wishlist is empty.</p></div>
                  ) : (
                    <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
                      {wishlist.map(item => (
                        <div key={item.id} className="border border-gray-200 rounded-xl p-3 flex gap-4 relative group">
                           <img src={item.cover_url} className="w-16 h-24 object-cover rounded bg-gray-100" alt=""/>
                           <div className="flex flex-col justify-center"><h4 className="font-bold text-sm line-clamp-1">{item.title}</h4><p className="text-xs text-gray-500">{item.author}</p><p className="font-bold text-emerald-700 mt-2">৳{item.selling_price}</p></div>
                           <button onClick={() => removeFromWishlist({id: item.bookId})} className="absolute top-3 right-3 text-red-400 hover:text-red-600 bg-white rounded-full p-1 shadow-sm"><Trash2Icon size={16}/></button>
                        </div>
                      ))}
                    </div>
                  )}
                </div>
              )}
              {activeTab === 'profile' && (
                <div>
                   <div className="flex justify-between items-center mb-6 border-b pb-2"><h3 className="text-xl font-black">Profile Settings</h3>{!isEditingProfile && <button onClick={()=>setIsEditingProfile(true)} className="text-sm font-bold text-emerald-600 flex items-center gap-1"><EditIcon size={14}/> Edit</button>}</div>
                   {isEditingProfile ? (
                     <form onSubmit={saveProfile} className="space-y-4 max-w-md">
                        <div><label className="block text-sm font-bold mb-1">Full Name</label><input required type="text" className="w-full border rounded p-2" value={profileData.name} onChange={e=>setProfileData({...profileData, name:e.target.value})}/></div>
                        <div><label className="block text-sm font-bold mb-1">Phone</label><input required type="tel" className="w-full border rounded p-2" value={profileData.phone} onChange={e=>setProfileData({...profileData, phone:e.target.value})}/></div>
                        <div><label className="block text-sm font-bold mb-1">Address</label><textarea required rows="2" className="w-full border rounded p-2" value={profileData.address} onChange={e=>setProfileData({...profileData, address:e.target.value})}></textarea></div>
                        <div className="flex gap-2 pt-2"><button type="submit" className="bg-emerald-600 text-white px-4 py-2 rounded font-bold">Save</button>{userProfile && <button type="button" onClick={()=>setIsEditingProfile(false)} className="bg-gray-200 px-4 py-2 rounded font-bold">Cancel</button>}</div>
                     </form>
                   ) : (
                     <div className="space-y-4 text-sm">
                        <div><span className="text-gray-500 block">Name</span><span className="font-bold">{userProfile?.name}</span></div>
                        <div><span className="text-gray-500 block">Phone</span><span className="font-bold">{userProfile?.phone}</span></div>
                        <div><span className="text-gray-500 block">Address</span><span className="font-bold">{userProfile?.address}</span></div>
                     </div>
                   )}
                </div>
              )}
            </div>
          </div>
        </div>
      );
    }

    // ================= ADMIN PORTAL =================
    function AdminPortal({ isAdminAuth, setIsAdminAuth, books, orders, showToast, onRequestDeleteBook }) {
      const [password, setPassword] = useState('');
      const [adminView, setAdminView] = useState('dashboard');
      const [formData, setFormData] = useState({ title: '', author: '', publisher: '', category: CATEGORIES[0], regular_price: '', selling_price: '', stock: '', cover_url: '', description: '', language: 'Bengali', pages: '' });
      const [editingBookId, setEditingBookId] = useState(null);

      if (!isAdminAuth) {
        return (
          <div className="min-h-[60vh] flex items-center justify-center">
            <form onSubmit={(e) => { e.preventDefault(); if (password === ADMIN_PASSWORD) setIsAdminAuth(true); else showToast("Invalid Password", "error"); }} className="bg-white p-8 rounded-xl shadow-sm border border-gray-200 max-w-sm w-full text-center">
              <LockIcon size={32} className="mx-auto text-emerald-700 mb-4"/>
              <h2 className="text-xl font-black mb-4">Admin Authentication</h2>
              <input type="password" required placeholder="Enter Password" value={password} onChange={e=>setPassword(e.target.value)} className="w-full border-2 border-gray-200 rounded p-3 mb-4 text-center font-mono focus:border-emerald-500 outline-none"/>
              <button type="submit" className="w-full bg-[#0f5132] text-white font-bold py-3 rounded">Login to Dashboard</button>
            </form>
          </div>
        );
      }

      const handleSaveBook = async (e) => {
        e.preventDefault();
        const reg = parseFloat(formData.regular_price), sell = parseFloat(formData.selling_price);
        if (sell > reg) { showToast("Selling price > Regular price", "error"); return; }
        
        const bookData = { ...formData, regular_price: reg, selling_price: sell, stock: parseInt(formData.stock), pages: parseInt(formData.pages)||0, discount: Math.round(((reg-sell)/reg)*100), updated_at: Date.now() };

        try {
          if (editingBookId) {
            await db.doc('artifacts/' + appId + '/public/data/books/' + editingBookId).update(bookData);
            showToast("Book updated");
          } else {
            await db.collection('artifacts/' + appId + '/public/data/books').add({ ...bookData, created_at: Date.now(), rating: 5 });
            showToast("Book added");
          }
          setAdminView('books'); setEditingBookId(null);
        } catch (err) { showToast("Error saving book", "error"); }
      };

      const updateOrderStatus = async (id, status) => {
        await db.doc('artifacts/' + appId + '/public/data/orders/' + id).update({ status });
        showToast(`Order marked as ${status}`);
      };

      return (
        <div className="flex flex-col md:flex-row bg-white min-h-[80vh] rounded-2xl shadow-sm border border-gray-200 overflow-hidden">
          <div className="md:w-64 bg-[#0B2C24] text-gray-300 p-4 flex flex-col">
            <h2 className="text-xl font-black text-white mb-6 flex items-center gap-2"><ShieldCheckIcon size={20}/> Admin Pro</h2>
            <nav className="space-y-2 font-bold text-sm flex-1">
              <button onClick={() => setAdminView('dashboard')} className={`w-full text-left p-3 rounded-lg flex items-center gap-3 ${adminView==='dashboard'?'bg-emerald-600 text-white':'hover:bg-white/10'}`}><LayoutDashboardIcon size={18}/> Dashboard</button>
              <button onClick={() => setAdminView('books')} className={`w-full text-left p-3 rounded-lg flex items-center gap-3 ${adminView==='books'?'bg-emerald-600 text-white':'hover:bg-white/10'}`}><BookOpenIcon size={18}/> Manage Books</button>
              <button onClick={() => { setFormData({ title: '', author: '', publisher: '', category: CATEGORIES[0], regular_price: '', selling_price: '', stock: '', cover_url: '', description: '', language: 'Bengali', pages: '' }); setEditingBookId(null); setAdminView('add_book'); }} className={`w-full text-left p-3 rounded-lg flex items-center gap-3 ${adminView==='add_book'?'bg-emerald-600 text-white':'hover:bg-white/10'}`}><PlusIcon size={18}/> Add Book</button>
              <button onClick={() => setAdminView('orders')} className={`w-full text-left p-3 rounded-lg flex items-center gap-3 ${adminView==='orders'?'bg-emerald-600 text-white':'hover:bg-white/10'}`}><ListOrderedIcon size={18}/> Orders ({orders.filter(o=>o.status==='Pending').length})</button>
            </nav>
            <button onClick={() => setIsAdminAuth(false)} className="mt-auto p-3 text-red-400 font-bold flex items-center gap-2 hover:bg-white/5 rounded-lg"><LogOutIcon size={18}/> Logout</button>
          </div>
          
          <div className="flex-1 p-6 md:p-8 bg-gray-50/50 h-[80vh] overflow-y-auto">
            {adminView === 'dashboard' && (
              <div>
                 <h3 className="text-2xl font-black mb-6">Overview</h3>
                 <div className="grid grid-cols-2 md:grid-cols-4 gap-4 mb-8">
                    <div className="bg-white p-4 rounded-xl border shadow-sm"><p className="text-gray-500 text-xs font-bold uppercase mb-1">Total Sales</p><p className="text-2xl font-black text-emerald-700">৳{orders.reduce((s,o)=>s+o.totalAmount,0)}</p></div>
                    <div className="bg-white p-4 rounded-xl border shadow-sm"><p className="text-gray-500 text-xs font-bold uppercase mb-1">Orders</p><p className="text-2xl font-black text-blue-700">{orders.length}</p></div>
                    <div className="bg-white p-4 rounded-xl border shadow-sm"><p className="text-gray-500 text-xs font-bold uppercase mb-1">Products</p><p className="text-2xl font-black text-indigo-700">{books.length}</p></div>
                    <div className="bg-white p-4 rounded-xl border shadow-sm"><p className="text-gray-500 text-xs font-bold uppercase mb-1">Low Stock</p><p className="text-2xl font-black text-red-600">{books.filter(b=>b.stock<5).length}</p></div>
                 </div>
              </div>
            )}

            {adminView === 'books' && (
              <div>
                <h3 className="text-2xl font-black mb-4">Inventory</h3>
                <div className="bg-white rounded-xl shadow-sm border overflow-hidden">
                  <table className="w-full text-left text-sm">
                    <thead className="bg-gray-50 border-b">
                      <tr><th className="p-3">Title</th><th className="p-3">Price</th><th className="p-3">Stock</th><th className="p-3 text-right">Actions</th></tr>
                    </thead>
                    <tbody className="divide-y">
                      {books.map(b => (
                        <tr key={b.id} className="hover:bg-gray-50">
                          <td className="p-3"><p className="font-bold line-clamp-1">{b.title}</p><p className="text-xs text-gray-500">{b.author}</p></td>
                          <td className="p-3">৳{b.selling_price}</td>
                          <td className="p-3"><span className={`px-2 py-0.5 rounded text-xs font-bold ${b.stock>5?'bg-green-100 text-green-700':'bg-red-100 text-red-700'}`}>{b.stock}</span></td>
                          <td className="p-3 text-right flex justify-end gap-2">
                            <button onClick={()=>{setFormData(b);setEditingBookId(b.id);setAdminView('add_book');}} className="text-blue-500 p-1.5 hover:bg-blue-50 rounded transition" title="Edit Book"><EditIcon size={16}/></button>
                            <button onClick={()=>onRequestDeleteBook(b)} className="text-red-500 p-1.5 hover:bg-red-50 rounded transition" title="Delete Book"><Trash2Icon size={16}/></button>
                          </td>
                        </tr>
                      ))}
                      {books.length === 0 && (
                        <tr>
                          <td colSpan="4" className="text-center py-8 text-gray-500">No books found in inventory. Add a book to get started.</td>
                        </tr>
                      )}
                    </tbody>
                  </table>
                </div>
              </div>
            )}

            {adminView === 'add_book' && (
              <div className="max-w-3xl bg-white p-6 rounded-xl border">
                <h3 className="text-xl font-black mb-6">{editingBookId ? 'Edit' : 'Add'} Book</h3>
                <form onSubmit={handleSaveBook} className="space-y-4">
                   <div className="grid grid-cols-2 gap-4">
                      <div><label className="text-xs font-bold mb-1 block">Title *</label><input required className="w-full border p-2 rounded" value={formData.title} onChange={e=>setFormData({...formData,title:e.target.value})}/></div>
                      <div><label className="text-xs font-bold mb-1 block">Author *</label><input required className="w-full border p-2 rounded" value={formData.author} onChange={e=>setFormData({...formData,author:e.target.value})}/></div>
                      <div><label className="text-xs font-bold mb-1 block">Category *</label><select className="w-full border p-2 rounded" value={formData.category} onChange={e=>setFormData({...formData,category:e.target.value})}>{CATEGORIES.map(c=><option key={c} value={c}>{c}</option>)}</select></div>
                      <div><label className="text-xs font-bold mb-1 block">Image URL *</label><input required type="url" className="w-full border p-2 rounded" value={formData.cover_url} onChange={e=>setFormData({...formData,cover_url:e.target.value})}/></div>
                   </div>
                   <div className="grid grid-cols-3 gap-4">
                     <div><label className="text-xs font-bold mb-1 block">Regular Price *</label><input required type="number" className="w-full border p-2 rounded" value={formData.regular_price} onChange={e=>setFormData({...formData,regular_price:e.target.value})}/></div>
                     <div><label className="text-xs font-bold mb-1 block">Selling Price *</label><input required type="number" className="w-full border p-2 rounded" value={formData.selling_price} onChange={e=>setFormData({...formData,selling_price:e.target.value})}/></div>
                     <div><label className="text-xs font-bold mb-1 block">Stock *</label><input required type="number" className="w-full border p-2 rounded" value={formData.stock} onChange={e=>setFormData({...formData,stock:e.target.value})}/></div>
                   </div>
                   <div><label className="text-xs font-bold mb-1 block">Description</label><textarea rows="3" className="w-full border p-2 rounded" value={formData.description} onChange={e=>setFormData({...formData,description:e.target.value})}></textarea></div>
                   <button type="submit" className="bg-[#0f5132] text-white px-6 py-2 rounded font-bold">Save Book</button>
                </form>
              </div>
            )}

            {adminView === 'orders' && (
              <div>
                <h3 className="text-2xl font-black mb-4">Manage Orders</h3>
                <div className="space-y-4">
                  {orders.map(order => (
                    <div key={order.id} className="bg-white p-5 rounded-xl border flex flex-col md:flex-row justify-between gap-4">
                       <div>
                         <p className="font-bold">#{order.id.substring(0,8).toUpperCase()} <span className="text-xs text-gray-500 ml-2">{new Date(order.created_at).toLocaleString()}</span></p>
                         <p className="text-sm font-medium">{order.customerInfo.name} - {order.customerInfo.phone}</p>
                         <p className="text-xs text-gray-500 mt-1">{order.items.map(i=>`${i.qty}x ${i.title}`).join(', ')}</p>
                         {order.couponUsed && <p className="text-xs font-bold text-emerald-600 mt-1 flex items-center gap-1"><TagIcon size={12}/> {order.couponUsed} Applied (Disc: ৳{order.discountAmount})</p>}
                       </div>
                       <div className="text-right flex flex-col items-end gap-2">
                         <p className="font-black text-lg">৳{order.totalAmount}</p>
                         <select value={order.status} onChange={e=>updateOrderStatus(order.id, e.target.value)} className="border rounded p-1 text-xs font-bold outline-none cursor-pointer">
                            <option value="Pending">Pending</option><option value="Processing">Processing</option><option value="Shipped">Shipped</option><option value="Delivered">Delivered</option><option value="Cancelled">Cancelled</option>
                         </select>
                       </div>
                    </div>
                  ))}
                </div>
              </div>
            )}
          </div>
        </div>
      );
    }

    // ================= SHARED / UTILS =================
    function CartDrawer({ isOpen, close, cart, books, updateCartQty, removeFromCart, cartSubtotal, deliveryCharge, cartGrandTotal, navigateTo }) {
      if (!isOpen) return null;
      return (
        <>
          <div className="fixed inset-0 bg-black/50 z-50 transition-opacity backdrop-blur-sm" onClick={close}></div>
          <div className={`fixed top-0 right-0 h-full w-full md:w-[400px] bg-white shadow-2xl z-50 transform flex flex-col ${isOpen ? 'translate-x-0' : 'translate-x-full'}`}>
            <div className="px-6 py-4 border-b flex items-center justify-between bg-gray-50"><h2 className="font-bold flex items-center gap-2"><ShoppingBagIcon size={18}/> Your Cart</h2><button onClick={close} className="p-1 hover:bg-gray-200 rounded-full"><XIcon size={20}/></button></div>
            <div className="flex-1 overflow-y-auto p-4 bg-white">
              {cart.length === 0 ? (
                <div className="h-full flex flex-col items-center justify-center text-gray-400 space-y-4"><ShoppingBagIcon size={48}/><p className="font-bold">Cart is empty</p></div>
              ) : (
                <div className="space-y-4">
                  {cart.map(item => {
                    const stock = books.find(b=>b.id === item.bookId)?.stock || item.qty;
                    return (
                      <div key={item.id} className="flex gap-4 border-b pb-4">
                        <img src={item.cover_url} className="w-16 h-24 object-cover rounded bg-gray-100" alt=""/>
                        <div className="flex-1 flex flex-col justify-between">
                          <div><div className="flex justify-between items-start"><h3 className="font-bold text-sm line-clamp-2 pr-2">{item.title}</h3><button onClick={()=>removeFromCart(item.id)} className="text-gray-300 hover:text-red-500"><Trash2Icon size={16}/></button></div><p className="font-bold text-gray-900 mt-1">৳{item.selling_price}</p></div>
                          <div className="flex items-center border rounded bg-gray-50 w-max"><button onClick={()=>updateCartQty(item.id, item.qty-1, stock)} className="px-2 py-1"><MinusIcon size={14}/></button><span className="w-8 text-center text-sm font-bold bg-white py-1 border-x">{item.qty}</span><button onClick={()=>updateCartQty(item.id, item.qty+1, stock)} className="px-2 py-1"><PlusIcon size={14}/></button></div>
                        </div>
                      </div>
                    )
                  })}
                </div>
              )}
            </div>
            {cart.length > 0 && (
              <div className="p-6 bg-gray-50 border-t space-y-3">
                <div className="flex justify-between text-sm"><span className="text-gray-600">Subtotal</span><span className="font-bold">৳{cartSubtotal}</span></div>
                <div className="flex justify-between text-sm"><span className="text-gray-600">Delivery</span><span className="font-bold">৳{deliveryCharge}</span></div>
                <div className="flex justify-between font-black text-lg border-t pt-3"><span>Total</span><span className="text-orange-600">৳{cartGrandTotal}</span></div>
                <button onClick={()=>{close(); navigateTo('checkout');}} className="w-full bg-[#0f5132] text-white font-bold py-3 rounded mt-2 hover:bg-emerald-900 shadow">Secure Checkout</button>
              </div>
            )}
          </div>
        </>
      );
    }

    function BookCard({ book, navigateTo, addToCart, wishlist, toggleWishlist }) {
      const isWishlisted = wishlist.some(w => w.bookId === book.id);
      return (
        <div className="bg-white rounded-xl border shadow-sm hover:shadow-lg transition-all group overflow-hidden flex flex-col relative">
          <button onClick={() => toggleWishlist(book)} className="absolute top-2 right-2 bg-white/80 backdrop-blur p-1.5 rounded-full shadow z-10 hover:scale-110"><HeartIcon size={16} className={isWishlisted ? "fill-pink-500 text-pink-500" : "text-gray-400"} /></button>
          <div className="relative pt-[140%] cursor-pointer overflow-hidden border-b" onClick={() => navigateTo('book', book)}>
            <img src={book.cover_url} className="absolute inset-0 w-full h-full object-cover group-hover:scale-105 transition duration-500" alt=""/>
            {book.discount > 0 && <div className="absolute top-2 left-2 bg-red-500 text-white text-[10px] font-black px-2 py-1 rounded shadow">-{book.discount}%</div>}
            {book.stock <= 0 && <div className="absolute inset-0 bg-white/70 flex items-center justify-center"><span className="bg-gray-900 text-white font-black px-3 py-1 rounded text-xs uppercase shadow">Out of Stock</span></div>}
          </div>
          <div className="p-3 flex flex-col flex-1">
            <h4 className="font-bold text-sm leading-tight mb-1 cursor-pointer hover:text-emerald-700 line-clamp-2" onClick={() => navigateTo('book', book)}>{book.title}</h4>
            <p className="text-[11px] text-gray-500 mb-2">{book.author}</p>
            <div className="mt-auto">
              <div className="flex items-center gap-2 mb-2"><span className="font-black text-emerald-700">৳{book.selling_price}</span>{book.regular_price > book.selling_price && <span className="text-[10px] text-gray-400 line-through">৳{book.regular_price}</span>}</div>
              <button onClick={() => addToCart(book)} disabled={book.stock <= 0} className={`w-full py-1.5 rounded text-xs font-bold transition flex items-center justify-center gap-1 ${book.stock > 0 ? 'bg-orange-50 text-orange-600 hover:bg-orange-500 hover:text-white border border-orange-200' : 'bg-gray-100 text-gray-400 cursor-not-allowed'}`}><ShoppingCartIcon size={14}/> {book.stock > 0 ? 'Add to Cart' : 'Sold Out'}</button>
            </div>
          </div>
        </div>
      );
    }

    function SectionHeader({ title, onAction }) {
      return (
        <div className="flex justify-between items-end mb-6"><div><h3 className="text-xl md:text-2xl font-black text-gray-900 tracking-tight">{title}</h3><div className="w-12 h-1 bg-emerald-600 mt-2 rounded"></div></div>{onAction && <button onClick={onAction} className="text-emerald-700 font-bold hover:underline text-sm flex items-center">View All <ChevronRightIcon size={14}/></button>}</div>
      );
    }

    function StatusBadge({ status }) {
      const styles = { 'Pending': 'bg-yellow-100 text-yellow-800', 'Processing': 'bg-blue-100 text-blue-800', 'Shipped': 'bg-indigo-100 text-indigo-800', 'Delivered': 'bg-green-100 text-green-800', 'Cancelled': 'bg-red-100 text-red-800' };
      return <span className={`font-black uppercase text-[10px] px-2 py-0.5 rounded ${styles[status] || styles['Pending']}`}>{status}</span>;
    }

    function ToastContainer({ toasts }) {
      return (
        <div className="fixed bottom-24 md:bottom-6 right-4 z-50 flex flex-col gap-2 pointer-events-none">
          {toasts.map(t => (
            <div key={t.id} className={`flex items-center gap-3 px-4 py-3 rounded-lg shadow-xl text-sm font-bold animate-slide-in-right ${t.type === 'error' ? 'bg-red-600 text-white' : 'bg-gray-900 text-white'}`}>
              {t.type === 'error' ? <AlertCircleIcon size={16}/> : <CheckCircleIcon size={16} className="text-emerald-400"/>} {t.message}
            </div>
          ))}
        </div>
      );
    }

    function MobileBottomNav({ navigateTo, currentView, setIsCartOpen, cartCount }) {
      return (
        <div className="md:hidden fixed bottom-0 left-0 w-full bg-white border-t flex justify-around p-3 z-30 shadow-[0_-4px_6px_-1px_rgba(0,0,0,0.05)] pb-6">
          <button onClick={() => navigateTo('home')} className={`flex flex-col items-center ${currentView === 'home' ? 'text-emerald-700' : 'text-gray-400'}`}><HomeIcon size={20}/><span className="text-[10px] mt-1 font-bold">Home</span></button>
          <button onClick={() => navigateTo('shop')} className={`flex flex-col items-center ${currentView === 'shop' ? 'text-emerald-700' : 'text-gray-400'}`}><GridIcon size={20}/><span className="text-[10px] mt-1 font-bold">Browse</span></button>
          <button onClick={() => setIsCartOpen(true)} className="relative flex flex-col items-center text-gray-400"><ShoppingCartIcon size={20}/>{cartCount > 0 && <span className="absolute -top-1 -right-2 bg-orange-500 text-white text-[10px] font-bold w-4 h-4 rounded-full flex items-center justify-center">{cartCount}</span>}<span className="text-[10px] mt-1 font-bold">Cart</span></button>
          <button onClick={() => navigateTo('my-account')} className={`flex flex-col items-center ${currentView === 'my-account' ? 'text-emerald-700' : 'text-gray-400'}`}><UserIcon size={20}/><span className="text-[10px] mt-1 font-bold">Account</span></button>
        </div>
      );
    }

    function Footer({ navigateTo }) {
      return (
        <footer className="bg-[#0B2C24] text-gray-400 pt-16 pb-6 text-sm relative border-t-4 border-emerald-600">
          <div className="max-w-7xl mx-auto px-4 grid grid-cols-1 md:grid-cols-4 gap-8 mb-8">
            <div>
              <h2 className="text-xl font-black text-white mb-2 flex items-center gap-2"><BookOpenIcon className="text-emerald-500"/>DACCA BOOKS</h2>
              <p className="mb-4 font-medium text-emerald-100/50">“পাঠের জন্য, পাঠকের জন্য”</p>
              <p>support@daccabooks.com</p>
              <a href={WHATSAPP_LINK} target="_blank" rel="noopener noreferrer" className="text-green-400 hover:text-green-300 font-bold flex items-center gap-1 mt-1"><MessageCircleIcon size={14}/> WhatsApp Support</a>
            </div>
            <div><h3 className="font-bold text-white mb-4 uppercase">Policies</h3><ul className="space-y-2 font-medium"><li>Terms of Service</li><li>Privacy Policy</li><li>Refund Policy</li></ul></div>
            <div><h3 className="font-bold text-white mb-4 uppercase">Customer Help</h3><ul className="space-y-2 font-medium"><li>FAQ</li><li>Contact Us</li><li><button onClick={()=>navigateTo('my-account')} className="hover:text-white">Track Order</button></li></ul></div>
            <div><h3 className="font-bold text-white mb-4 uppercase">Payments</h3><div className="flex gap-2"><span className="bg-white text-pink-600 font-black px-2 py-1 rounded text-xs">bKash</span><span className="bg-white text-orange-600 font-black px-2 py-1 rounded text-xs">Nagad</span></div></div>
          </div>
          <div className="border-t border-white/10 pt-6 flex flex-col md:flex-row justify-between items-center px-4 max-w-7xl mx-auto text-xs pb-16 md:pb-0">
            <p>&copy; {new Date().getFullYear()} Dacca Books. All rights reserved.</p>
            <button onClick={() => navigateTo('admin')} className="mt-4 md:mt-0 text-emerald-500 font-bold hover:text-white">Admin Portal</button>
          </div>
        </footer>
      );
    }

    // Mount to DOM
    ReactDOM.createRoot(document.getElementById('root')).render(<App />);
  </script>
</body>
</html>
