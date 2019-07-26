# Backend Routes
```ruby
  # GET / (home page)
  root 'static#home' 

  # POST /user (create user)
  resource :user, only: [ :create ] 

  # POST /session (log in)
  # DELETE /session (logout)
  resource :session, only: [ :create, :destroy ]

  # GET /wallets (dashboard)
  resources :wallets, only: [ :index ] do
    # GET /wallets/history (history graph data for all wallets)
    get :history, on: :collection, to: 'wallets#portfolio_history'

    # GET /wallets/:id/history (history graph data for wallet)
    get :history, on: :member, to: 'wallets#history'

    # GET /wallets/:wallet_id/transactions
    # POST /wallets/:wallet_id/transactions
    resources :transactions, only: [ :index, :create ] 
  end

  # GET /currencies (list currencies)
  # GET /currencies/:id (show currency information)
  resources :currencies, only: [ :index, :show ] do
    # GET /currencies/:id/history (history graph data for currency)
    get :history, on: :member
  end

  # GET /watches (list watches)
  # POST /watches (create new watch)
  # DELETE /watches/:id (remove watch)
  resources :watches, only: [ :index, :create, :destroy ]
  
```