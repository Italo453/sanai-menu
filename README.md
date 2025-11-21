<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SESI Lanches - Faça seu pedido online</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <script src="https://www.gstatic.com/firebasejs/9.6.10/firebase-app-compat.js"></script>
    <script src="https://www.gstatic.com/firebasejs/9.6.10/firebase-firestore-compat.js"></script>
    <style>
        :root {
            --sesi-blue: #0033A0;
            --sesi-red: #E4002B;
            --sesi-yellow: #FFD100;
            --sesi-light-gray: #F2F2F2;
            --sesi-dark-gray: #333333;
            --bg-color: #F2F2F2;
            --text-color: #333333;
            --card-bg: white;
            --header-bg: white;
            --footer-bg: #333333;
            --border-color: #ddd;
            --shadow-color: rgba(0,0,0,0.1);
            --bottom-nav-height: 65px;
            --safe-area-inset-bottom: env(safe-area-inset-bottom, 0px);
        }
        
        .dark-mode {
            --bg-color: #121212;
            --text-color: #e0e0e0;
            --card-bg: #1e1e1e;
            --header-bg: #1e1e1e;
            --footer-bg: #000000;
            --border-color: #333;
            --shadow-color: rgba(0,0,0,0.3);
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            -webkit-tap-highlight-color: transparent;
        }
        
        html {
            scroll-behavior: smooth;
        }
        
        body {
            background-color: var(--bg-color);
            color: var(--text-color);
            transition: background-color 0.3s, color 0.3s;
            padding-bottom: calc(var(--bottom-nav-height) + var(--safe-area-inset-bottom));
            overflow-x: hidden;
            line-height: 1.5;
        }
        
        .container {
            max-width: 100%;
            margin: 0 auto;
            padding: 0 16px;
        }
        
        /* Header Mobile Otimizado */
        header {
            background-color: var(--header-bg);
            box-shadow: 0 2px 10px var(--shadow-color);
            position: sticky;
            top: 0;
            z-index: 100;
            transition: background-color 0.3s;
            padding: 12px 0;
            backdrop-filter: blur(10px);
            -webkit-backdrop-filter: blur(10px);
        }
        
        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            display: flex;
            align-items: center;
            gap: 8px;
        }
        
        .logo img {
            height: 36px;
        }
        
        .logo h1 {
            color: var(--sesi-blue);
            font-size: 1.3rem;
            font-weight: 700;
        }
        
        .user-info {
            display: flex;
            align-items: center;
            gap: 12px;
        }
        
        .user-info span {
            font-weight: 500;
            font-size: 0.9rem;
            display: none;
        }
        
        .dark-mode-toggle {
            background: none;
            border: none;
            font-size: 1.4rem;
            color: var(--text-color);
            cursor: pointer;
            padding: 8px;
            border-radius: 50%;
            transition: all 0.3s ease;
            width: 44px;
            height: 44px;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        
        .dark-mode-toggle:hover {
            background-color: rgba(0,0,0,0.05);
        }
        
        .dark-mode .dark-mode-toggle:hover {
            background-color: rgba(255,255,255,0.1);
        }
        
        .btn {
            padding: 12px 18px;
            border: none;
            border-radius: 10px;
            cursor: pointer;
            font-weight: 600;
            transition: all 0.2s ease;
            font-size: 0.95rem;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 6px;
            min-height: 44px;
        }
        
        .btn:active {
            transform: scale(0.98);
        }
        
        .btn-primary {
            background-color: var(--sesi-blue);
            color: white;
        }
        
        .btn-primary:hover, .btn-primary:active {
            background-color: #00257a;
        }
        
        .btn-secondary {
            background-color: var(--sesi-red);
            color: white;
        }
        
        .btn-secondary:hover, .btn-secondary:active {
            background-color: #c40024;
        }
        
        .btn-outline {
            background-color: transparent;
            border: 2px solid var(--sesi-blue);
            color: var(--sesi-blue);
        }
        
        .btn-outline:hover, .btn-outline:active {
            background-color: var(--sesi-blue);
            color: white;
        }
        
        /* Main Content Otimizado */
        main {
            min-height: calc(100vh - 140px);
            padding: 20px 0;
        }
        
        .screen {
            display: none;
            background-color: var(--card-bg);
            border-radius: 16px;
            box-shadow: 0 4px 20px var(--shadow-color);
            padding: 20px;
            margin-bottom: 20px;
            transition: all 0.3s ease;
            animation: fadeIn 0.3s ease;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        .screen.active {
            display: block;
        }
        
        /* Welcome Screen Melhorada */
        .welcome-content {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 30px;
            text-align: center;
        }
        
        .welcome-text {
            width: 100%;
        }
        
        .welcome-text h2 {
            color: var(--sesi-blue);
            font-size: 2rem;
            margin-bottom: 15px;
            font-weight: 700;
            line-height: 1.2;
        }
        
        .welcome-text p {
            font-size: 1.1rem;
            margin-bottom: 30px;
            color: #666;
        }
        
        .welcome-buttons {
            display: flex;
            flex-direction: column;
            gap: 12px;
            width: 100%;
        }
        
        .welcome-buttons .btn {
            padding: 16px;
            font-size: 1.1rem;
            width: 100%;
            border-radius: 12px;
        }
        
        .welcome-image {
            width: 100%;
            text-align: center;
            border-radius: 16px;
            overflow: hidden;
        }
        
        .welcome-image img {
            width: 100%;
            height: auto;
            border-radius: 16px;
            box-shadow: 0 8px 25px var(--shadow-color);
        }
        
        /* Forms Melhorados */
        .login-form, .register-form, .edit-profile-form {
            width: 100%;
            margin: 0 auto;
            text-align: center;
        }
        
        .login-form h2, .register-form h2, .edit-profile-form h2 {
            color: var(--sesi-blue);
            margin-bottom: 30px;
            font-size: 1.8rem;
            font-weight: 700;
        }
        
        .form-group {
            margin-bottom: 20px;
            text-align: left;
        }
        
        .form-group label {
            display: block;
            margin-bottom: 8px;
            font-weight: 600;
            font-size: 0.95rem;
            color: var(--text-color);
        }
        
        .form-group input {
            width: 100%;
            padding: 16px;
            border: 2px solid var(--border-color);
            border-radius: 12px;
            font-size: 1rem;
            background-color: var(--card-bg);
            color: var(--text-color);
            transition: all 0.3s;
            min-height: 50px;
        }
        
        .form-group input:focus {
            border-color: var(--sesi-blue);
            outline: none;
            box-shadow: 0 0 0 3px rgba(0, 51, 160, 0.1);
        }
        
        .form-switch {
            margin-top: 25px;
            font-size: 1rem;
        }
        
        .form-switch a {
            color: var(--sesi-blue);
            text-decoration: none;
            font-weight: 600;
        }
        
        /* Menu Screen Otimizada */
        .menu-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
        }
        
        .menu-header h2 {
            font-size: 1.8rem;
            font-weight: 700;
        }
        
        .menu-actions {
            display: flex;
            gap: 8px;
        }
        
        .menu-actions .btn {
            padding: 10px 14px;
            font-size: 0.9rem;
            min-height: 44px;
        }
        
        .search-filter-container {
            display: flex;
            flex-direction: column;
            gap: 15px;
            margin-bottom: 20px;
        }
        
        .search-box {
            width: 100%;
            position: relative;
        }
        
        .search-box input {
            width: 100%;
            padding: 16px 50px 16px 20px;
            border: 2px solid var(--border-color);
            border-radius: 25px;
            font-size: 1rem;
            background-color: var(--card-bg);
            color: var(--text-color);
            transition: all 0.3s;
            min-height: 50px;
        }
        
        .search-box input:focus {
            border-color: var(--sesi-blue);
            box-shadow: 0 0 0 3px rgba(0, 51, 160, 0.1);
        }
        
        .search-box i {
            position: absolute;
            right: 20px;
            top: 50%;
            transform: translateY(-50%);
            color: #999;
            font-size: 1.1rem;
        }
        
        .price-filter {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .price-filter label {
            font-size: 0.95rem;
            font-weight: 600;
            white-space: nowrap;
        }
        
        .price-filter select {
            padding: 12px 16px;
            border: 2px solid var(--border-color);
            border-radius: 10px;
            background-color: var(--card-bg);
            color: var(--text-color);
            width: 65%;
            font-size: 0.95rem;
            min-height: 44px;
        }
        
        /* Categorias com Scroll Suave */
        .menu-categories {
            display: flex;
            gap: 10px;
            margin-bottom: 25px;
            overflow-x: auto;
            padding-bottom: 10px;
            -webkit-overflow-scrolling: touch;
            scrollbar-width: none;
        }
        
        .menu-categories::-webkit-scrollbar {
            display: none;
        }
        
        .category-btn {
            padding: 12px 20px;
            background-color: var(--sesi-light-gray);
            border: none;
            border-radius: 25px;
            cursor: pointer;
            font-weight: 600;
            white-space: nowrap;
            transition: all 0.3s ease;
            font-size: 0.9rem;
            min-height: 44px;
            flex-shrink: 0;
        }
        
        .category-btn.active {
            background-color: var(--sesi-blue);
            color: white;
            transform: scale(1.05);
        }
        
        .category-btn:active {
            transform: scale(0.95);
        }
        
        /* Grid de Itens Otimizado - MELHORADO para 2 colunas no mobile */
        .menu-items {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 15px;
        }
        
        .menu-item {
            border: 2px solid var(--border-color);
            border-radius: 16px;
            overflow: hidden;
            transition: all 0.3s ease;
            background-color: var(--card-bg);
            position: relative;
        }
        
        .menu-item:active {
            transform: scale(0.98);
        }
        
        .item-image {
            height: 140px;
            background: linear-gradient(135deg, #f5f5f5, #e0e0e0);
            display: flex;
            align-items: center;
            justify-content: center;
            overflow: hidden;
            position: relative;
        }
        
        .item-image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.3s ease;
        }
        
        .menu-item:hover .item-image img {
            transform: scale(1.05);
        }
        
        .item-details {
            padding: 15px;
        }
        
        .item-name {
            font-weight: 700;
            margin-bottom: 8px;
            font-size: 1rem;
            line-height: 1.3;
        }
        
        .item-description {
            color: #666;
            font-size: 0.85rem;
            margin-bottom: 10px;
            line-height: 1.4;
            display: -webkit-box;
            -webkit-line-clamp: 2;
            -webkit-box-orient: vertical;
            overflow: hidden;
        }
        
        .item-ingredients {
            color: #888;
            font-size: 0.75rem;
            margin-bottom: 15px;
            font-style: italic;
            line-height: 1.3;
        }
        
        .item-info {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
        }
        
        .item-price {
            font-weight: 700;
            color: var(--sesi-red);
            font-size: 1.1rem;
        }
        
        .item-time {
            font-size: 0.8rem;
            color: #666;
            display: flex;
            align-items: center;
            gap: 5px;
        }
        
        .item-actions {
            display: flex;
            gap: 8px;
            margin-top: 10px;
        }
        
        .add-to-cart {
            flex: 1;
            padding: 12px;
            background-color: var(--sesi-blue);
            color: white;
            border: none;
            border-radius: 10px;
            cursor: pointer;
            font-weight: 700;
            font-size: 0.9rem;
            transition: all 0.2s ease;
            min-height: 44px;
        }
        
        .add-to-cart:active {
            background-color: #00257a;
            transform: scale(0.98);
        }
        
        .favorite-btn {
            width: 44px;
            height: 44px;
            background-color: var(--sesi-light-gray);
            color: #999;
            border: none;
            border-radius: 10px;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.2s ease;
            font-size: 1.1rem;
        }
        
        .favorite-btn.active {
            background-color: #ffebee;
            color: var(--sesi-red);
        }
        
        .favorite-btn:active {
            transform: scale(0.95);
        }
        
        /* Payment Screen Melhorada */
        .payment-options {
            display: grid;
            grid-template-columns: 1fr;
            gap: 15px;
            margin-bottom: 25px;
        }
        
        .payment-option {
            border: 2px solid var(--border-color);
            border-radius: 16px;
            padding: 20px;
            cursor: pointer;
            transition: all 0.3s ease;
            background-color: var(--card-bg);
            display: flex;
            align-items: center;
            gap: 15px;
        }
        
        .payment-option:active {
            transform: scale(0.98);
        }
        
        .payment-option.selected {
            border-color: var(--sesi-blue);
            background-color: rgba(0, 51, 160, 0.05);
            box-shadow: 0 4px 15px rgba(0, 51, 160, 0.1);
        }
        
        .payment-option-icon {
            width: 50px;
            height: 50px;
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
            background-color: var(--sesi-light-gray);
            color: var(--sesi-blue);
        }
        
        .payment-option.selected .payment-option-icon {
            background-color: var(--sesi-blue);
            color: white;
        }
        
        .payment-option-content {
            flex: 1;
        }
        
        .payment-option h3 {
            margin-bottom: 5px;
            color: var(--sesi-blue);
            font-size: 1.1rem;
        }
        
        .payment-option p {
            font-size: 0.9rem;
            color: #666;
            line-height: 1.4;
        }
        
        .payment-checkmark {
            color: var(--sesi-blue);
            font-size: 1.2rem;
            opacity: 0;
            transition: opacity 0.3s;
        }
        
        .payment-option.selected .payment-checkmark {
            opacity: 1;
        }
        
        .qr-code-container {
            text-align: center;
            margin: 25px 0;
            padding: 20px;
            background-color: var(--sesi-light-gray);
            border-radius: 16px;
            transition: background-color 0.3s;
        }
        
        .qr-code {
            width: 200px;
            height: 200px;
            margin: 0 auto 15px;
            background-color: white;
            display: flex;
            align-items: center;
            justify-content: center;
            border: 2px solid var(--border-color);
            border-radius: 12px;
        }
        
        .pix-info {
            background-color: var(--card-bg);
            padding: 15px;
            border-radius: 12px;
            margin-top: 15px;
            text-align: left;
            max-width: 100%;
            transition: background-color 0.3s;
            font-size: 0.9rem;
        }
        
        /* Cart Screen Melhorada */
        .cart-items {
            margin-bottom: 25px;
        }
        
        .cart-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 0;
            border-bottom: 2px solid var(--border-color);
            gap: 15px;
        }
        
        .cart-item-details {
            flex-grow: 1;
        }
        
        .cart-item-name {
            font-weight: 600;
            margin-bottom: 5px;
            font-size: 1.1rem;
        }
        
        .cart-item-price {
            color: var(--sesi-red);
            font-weight: 700;
            font-size: 1.1rem;
        }
        
        .cart-item-actions {
            display: flex;
            align-items: center;
            gap: 12px;
        }
        
        .cart-item-quantity {
            display: flex;
            align-items: center;
            gap: 12px;
            background: var(--sesi-light-gray);
            border-radius: 25px;
            padding: 8px;
        }
        
        .quantity-btn {
            width: 36px;
            height: 36px;
            border: 2px solid var(--border-color);
            background-color: var(--card-bg);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            transition: all 0.2s ease;
            font-size: 1.1rem;
            font-weight: bold;
        }
        
        .quantity-btn:active {
            background-color: var(--sesi-light-gray);
            transform: scale(0.9);
        }
        
        .cart-total {
            text-align: right;
            font-size: 1.4rem;
            font-weight: 700;
            margin-bottom: 25px;
            padding-top: 20px;
            border-top: 3px solid var(--border-color);
        }
        
        .remove-btn {
            background-color: var(--sesi-red);
            color: white;
            border: none;
            border-radius: 8px;
            padding: 8px 12px;
            cursor: pointer;
            font-size: 0.8rem;
            transition: all 0.2s ease;
            min-height: 36px;
        }
        
        .remove-btn:active {
            background-color: #c40024;
            transform: scale(0.95);
        }
        
        .empty-cart-btn {
            background-color: #ff6b6b;
            color: white;
            border: none;
            border-radius: 10px;
            padding: 14px 18px;
            cursor: pointer;
            margin-right: 10px;
            font-size: 0.95rem;
            min-height: 44px;
        }
        
        .empty-cart-btn:active {
            background-color: #ff5252;
            transform: scale(0.98);
        }
        
        .cart-actions {
            display: flex;
            justify-content: space-between;
            margin-bottom: 20px;
        }
        
        /* Profile Screen - NOVA */
        .profile-header {
            display: flex;
            flex-direction: column;
            align-items: center;
            text-align: center;
            margin-bottom: 30px;
            padding-bottom: 20px;
            border-bottom: 2px solid var(--border-color);
        }
        
        .profile-avatar {
            width: 100px;
            height: 100px;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--sesi-blue), var(--sesi-red));
            display: flex;
            align-items: center;
            justify-content: center;
            margin-bottom: 15px;
            color: white;
            font-size: 2.5rem;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
            overflow: hidden;
        }
        
        .profile-avatar img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        
        .profile-info h2 {
            color: var(--sesi-blue);
            margin-bottom: 5px;
            font-size: 1.5rem;
        }
        
        .profile-info p {
            color: #666;
            font-size: 1rem;
        }
        
        .profile-stats {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 15px;
            margin-bottom: 30px;
        }
        
        .stat-card {
            background-color: var(--sesi-light-gray);
            border-radius: 12px;
            padding: 15px;
            text-align: center;
            transition: all 0.3s ease;
        }
        
        .stat-card:active {
            transform: scale(0.98);
        }
        
        .stat-number {
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--sesi-blue);
            margin-bottom: 5px;
        }
        
        .stat-label {
            font-size: 0.8rem;
            color: #666;
        }
        
        .profile-actions {
            display: flex;
            flex-direction: column;
            gap: 12px;
            margin-bottom: 25px;
        }
        
        .profile-action-btn {
            display: flex;
            align-items: center;
            gap: 15px;
            padding: 16px;
            background-color: var(--card-bg);
            border: 2px solid var(--border-color);
            border-radius: 12px;
            cursor: pointer;
            transition: all 0.3s ease;
            text-align: left;
            width: 100%;
            font-size: 1rem;
            color: var(--text-color);
        }
        
        .profile-action-btn:active {
            transform: scale(0.98);
            background-color: var(--sesi-light-gray);
        }
        
        .profile-action-btn i {
            width: 24px;
            font-size: 1.2rem;
            color: var(--sesi-blue);
        }
        
        .logout-btn {
            background-color: #ff6b6b;
            color: white;
            border: none;
            border-radius: 12px;
            padding: 16px;
            cursor: pointer;
            font-weight: 600;
            font-size: 1rem;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            width: 100%;
            margin-top: 10px;
        }
        
        .logout-btn:active {
            background-color: #ff5252;
            transform: scale(0.98);
        }
        
        /* Edit Profile Screen - NOVA */
        .edit-profile-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 25px;
        }
        
        .edit-profile-header h2 {
            font-size: 1.8rem;
            font-weight: 700;
            color: var(--sesi-blue);
        }
        
        .avatar-upload {
            display: flex;
            flex-direction: column;
            align-items: center;
            margin-bottom: 25px;
        }
        
        .avatar-preview {
            width: 120px;
            height: 120px;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--sesi-blue), var(--sesi-red));
            display: flex;
            align-items: center;
            justify-content: center;
            margin-bottom: 15px;
            color: white;
            font-size: 3rem;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
            position: relative;
            overflow: hidden;
        }
        
        .avatar-preview img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        
        .avatar-upload-btn {
            background-color: var(--sesi-light-gray);
            border: 2px dashed var(--border-color);
            border-radius: 10px;
            padding: 12px 20px;
            cursor: pointer;
            transition: all 0.3s ease;
            text-align: center;
            font-size: 0.9rem;
            color: #666;
        }
        
        .avatar-upload-btn:active {
            background-color: var(--border-color);
            transform: scale(0.98);
        }
        
        .password-change {
            margin-top: 25px;
            padding-top: 25px;
            border-top: 2px solid var(--border-color);
        }
        
        .password-change h3 {
            color: var(--sesi-blue);
            margin-bottom: 20px;
            font-size: 1.3rem;
        }
        
        .form-actions {
            display: flex;
            gap: 12px;
            margin-top: 30px;
        }
        
        .form-actions .btn {
            flex: 1;
        }
        
        /* Order History Screen Melhorada */
        .order-history-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
        }
        
        .order-history-header h2 {
            font-size: 1.8rem;
            font-weight: 700;
        }
        
        .order-card {
            background-color: var(--card-bg);
            border: 2px solid var(--border-color);
            border-radius: 16px;
            padding: 20px;
            margin-bottom: 15px;
            transition: all 0.3s ease;
        }
        
        .order-card:active {
            transform: scale(0.98);
        }
        
        .order-header {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            margin-bottom: 15px;
        }
        
        .order-number {
            font-weight: 700;
            color: var(--sesi-blue);
            font-size: 1.1rem;
        }
        
        .order-date {
            color: #666;
            font-size: 0.9rem;
            margin-top: 5px;
        }
        
        .order-status {
            padding: 6px 12px;
            border-radius: 20px;
            font-size: 0.8rem;
            font-weight: 600;
        }
        
        .status-pago {
            background-color: #e8f5e8;
            color: #2e7d32;
        }
        
        .status-pendente {
            background-color: #fff3e0;
            color: #ef6c00;
        }
        
        .order-items {
            margin-bottom: 15px;
        }
        
        .order-item {
            display: flex;
            justify-content: space-between;
            padding: 8px 0;
            border-bottom: 1px solid var(--border-color);
        }
        
        .order-item:last-child {
            border-bottom: none;
        }
        
        .order-footer {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding-top: 15px;
            border-top: 2px solid var(--border-color);
        }
        
        .order-total {
            font-weight: 700;
            color: var(--sesi-red);
            font-size: 1.2rem;
        }
        
        /* Estilos para Ajuda & Suporte - NOVOS */
        .help-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 25px;
        }
        
        .help-header h2 {
            font-size: 1.8rem;
            font-weight: 700;
            color: var(--sesi-blue);
        }
        
        .help-section {
            background-color: var(--card-bg);
            border: 2px solid var(--border-color);
            border-radius: 16px;
            padding: 20px;
            margin-bottom: 20px;
            transition: all 0.3s ease;
        }
        
        .help-section h3 {
            color: var(--sesi-blue);
            margin-bottom: 15px;
            font-size: 1.3rem;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .help-section h3 i {
            color: var(--sesi-red);
        }
        
        /* FAQ Styles */
        .faq-list {
            display: flex;
            flex-direction: column;
            gap: 12px;
        }
        
        .faq-item {
            border: 2px solid var(--border-color);
            border-radius: 12px;
            overflow: hidden;
            transition: all 0.3s ease;
        }
        
        .faq-question {
            padding: 16px;
            background-color: var(--sesi-light-gray);
            cursor: pointer;
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-weight: 600;
            transition: background-color 0.3s ease;
        }
        
        .faq-question:active {
            background-color: var(--border-color);
        }
        
        .faq-question i {
            transition: transform 0.3s ease;
            color: var(--sesi-blue);
        }
        
        .faq-item.active .faq-question i {
            transform: rotate(180deg);
        }
        
        .faq-answer {
            padding: 0 16px;
            max-height: 0;
            overflow: hidden;
            transition: all 0.3s ease;
            background-color: var(--card-bg);
        }
        
        .faq-item.active .faq-answer {
            padding: 16px;
            max-height: 500px;
        }
        
        /* Contact Options */
        .contact-options {
            display: flex;
            flex-direction: column;
            gap: 15px;
        }
        
        .contact-option {
            display: flex;
            align-items: center;
            gap: 15px;
            padding: 15px;
            border: 2px solid var(--border-color);
            border-radius: 12px;
            transition: all 0.3s ease;
        }
        
        .contact-option:active {
            transform: scale(0.98);
            background-color: var(--sesi-light-gray);
        }
        
        .contact-icon {
            width: 50px;
            height: 50px;
            border-radius: 12px;
            background-color: var(--sesi-light-gray);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.3rem;
            color: var(--sesi-blue);
            flex-shrink: 0;
        }
        
        .contact-info {
            flex: 1;
        }
        
        .contact-info h4 {
            margin-bottom: 5px;
            color: var(--sesi-blue);
        }
        
        .contact-info p {
            font-weight: 600;
            margin-bottom: 3px;
        }
        
        .contact-info small {
            color: #666;
            font-size: 0.8rem;
        }
        
        .contact-btn {
            padding: 10px 15px;
            font-size: 0.9rem;
            white-space: nowrap;
            min-height: 44px;
        }
        
        /* App Info */
        .app-info {
            display: flex;
            flex-direction: column;
            gap: 12px;
        }
        
        .info-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 12px 0;
            border-bottom: 1px solid var(--border-color);
        }
        
        .info-item:last-child {
            border-bottom: none;
        }
        
        .info-item span:first-child {
            color: #666;
            font-weight: 500;
        }
        
        .info-item span:last-child {
            font-weight: 600;
            color: var(--sesi-blue);
        }
        
        /* Rating Section */
        .rating-section {
            text-align: center;
        }
        
        .stars {
            display: flex;
            justify-content: center;
            gap: 8px;
            margin: 15px 0;
        }
        
        .stars i {
            font-size: 2rem;
            color: #ddd;
            cursor: pointer;
            transition: color 0.2s ease, transform 0.2s ease;
        }
        
        .stars i:hover,
        .stars i.active {
            color: var(--sesi-yellow);
            transform: scale(1.1);
        }
        
        .stars i:active {
            transform: scale(0.95);
        }
        
        #submit-rating {
            width: 100%;
            margin-top: 10px;
        }
        
        /* Bottom Navigation Melhorada */
        .bottom-nav {
            position: fixed;
            bottom: 0;
            left: 0;
            right: 0;
            background-color: var(--header-bg);
            box-shadow: 0 -4px 20px var(--shadow-color);
            display: flex;
            justify-content: space-around;
            align-items: center;
            height: var(--bottom-nav-height);
            z-index: 100;
            transition: background-color 0.3s;
            padding-bottom: var(--safe-area-inset-bottom);
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
        }
        
        .nav-item {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            flex: 1;
            height: 100%;
            text-decoration: none;
            color: #666;
            font-size: 0.75rem;
            transition: all 0.3s ease;
            padding: 8px 0;
            position: relative;
            min-height: 65px;
        }
        
        .nav-item.active {
            color: var(--sesi-blue);
            transform: translateY(-2px);
        }
        
        .nav-item i {
            font-size: 1.4rem;
            margin-bottom: 4px;
            transition: transform 0.3s ease;
        }
        
        .nav-item.active i {
            transform: scale(1.1);
        }
        
        .nav-badge {
            position: absolute;
            top: 8px;
            right: 20%;
            background-color: var(--sesi-red);
            color: white;
            border-radius: 50%;
            width: 20px;
            height: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 0.7rem;
            font-weight: bold;
            box-shadow: 0 2px 5px rgba(0,0,0,0.2);
        }
        
        /* Toast Notifications Melhoradas */
        .toast {
            position: fixed;
            bottom: 100px;
            left: 50%;
            transform: translateX(-50%);
            background-color: #333;
            color: white;
            padding: 16px 24px;
            border-radius: 12px;
            z-index: 1000;
            box-shadow: 0 8px 25px rgba(0,0,0,0.15);
            animation: toastIn 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            max-width: 90%;
            text-align: center;
            font-weight: 600;
            backdrop-filter: blur(10px);
            -webkit-backdrop-filter: blur(10px);
        }
        
        .toast.success {
            background-color: #4CAF50;
        }
        
        .toast.error {
            background-color: #f44336;
        }
        
        .toast.info {
            background-color: #2196F3;
        }
        
        @keyframes toastIn {
            from { 
                bottom: 50px; 
                opacity: 0; 
                transform: translateX(-50%) scale(0.8);
            }
            to { 
                bottom: 100px; 
                opacity: 1; 
                transform: translateX(-50%) scale(1);
            }
        }
        
        /* Loading States */
        .loading {
            display: inline-block;
            width: 22px;
            height: 22px;
            border: 3px solid rgba(255,255,255,.3);
            border-radius: 50%;
            border-top-color: #fff;
            animation: spin 1s ease-in-out infinite;
        }
        
        @keyframes spin {
            to { transform: rotate(360deg); }
        }
        
        /* Empty States */
        .empty-state {
            text-align: center;
            padding: 60px 20px;
            color: #666;
        }
        
        .empty-state i {
            font-size: 4rem;
            margin-bottom: 20px;
            color: #ccc;
        }
        
        .empty-state h3 {
            font-size: 1.3rem;
            margin-bottom: 10px;
            color: #888;
        }
        
        /* Novas telas - Favoritos e Notificações */
        .favorites-screen, .notifications-screen {
            display: none;
        }
        
        .favorites-screen.active, .notifications-screen.active {
            display: block;
        }
        
        .favorites-header, .notifications-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
        }
        
        .favorites-header h2, .notifications-header h2 {
            font-size: 1.8rem;
            font-weight: 700;
        }
        
        .notification-item {
            background-color: var(--card-bg);
            border: 2px solid var(--border-color);
            border-radius: 16px;
            padding: 20px;
            margin-bottom: 15px;
            transition: all 0.3s ease;
        }
        
        .notification-item:active {
            transform: scale(0.98);
        }
        
        .notification-item.unread {
            background-color: rgba(0, 51, 160, 0.05);
            border-color: var(--sesi-blue);
        }
        
        .notification-header {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            margin-bottom: 10px;
        }
        
        .notification-title {
            font-weight: 700;
            color: var(--sesi-blue);
            font-size: 1.1rem;
        }
        
        .notification-time {
            color: #666;
            font-size: 0.9rem;
        }
        
        .notification-content {
            color: #666;
            line-height: 1.4;
        }
        
        /* Media Queries para Tablets */
        @media (min-width: 768px) {
            .container {
                max-width: 720px;
                padding: 0 20px;
            }
            
            .menu-items {
                grid-template-columns: repeat(3, 1fr);
            }
            
            .user-info span {
                display: inline;
            }
            
            .welcome-content {
                flex-direction: row;
                text-align: left;
                gap: 50px;
            }
            
            .welcome-text {
                flex: 1;
            }
            
            .welcome-image {
                flex: 1;
            }
            
            .welcome-buttons {
                flex-direction: row;
            }
            
            .payment-options {
                grid-template-columns: repeat(2, 1fr);
            }
            
            .profile-stats {
                grid-template-columns: repeat(3, 1fr);
            }
            
            .form-actions {
                flex-direction: row;
            }
            
            .contact-options {
                flex-direction: row;
                flex-wrap: wrap;
            }
            
            .contact-option {
                flex: 1;
                min-width: 200px;
            }
        }
        
        /* Media Queries para Desktop */
        @media (min-width: 1024px) {
            .container {
                max-width: 1200px;
            }
            
            .menu-items {
                grid-template-columns: repeat(4, 1fr);
            }
            
            .payment-options {
                grid-template-columns: repeat(3, 1fr);
            }
        }
        
        /* Melhorias Mobile - Tamanhos de fonte responsivos */
        @media (max-width: 360px) {
            .logo h1 {
                font-size: 1.1rem;
            }
            
            .welcome-text h2 {
                font-size: 1.7rem;
            }
            
            .menu-header h2 {
                font-size: 1.5rem;
            }
            
            .profile-info h2 {
                font-size: 1.3rem;
            }
            
            .order-history-header h2 {
                font-size: 1.5rem;
            }
            
            .edit-profile-header h2 {
                font-size: 1.5rem;
            }
            
            .help-header h2 {
                font-size: 1.5rem;
            }
        }
        
        /* Melhorias Mobile - Ajustes de espaçamento */
        @media (max-width: 480px) {
            .container {
                padding: 0 12px;
            }
            
            .screen {
                padding: 16px;
            }
            
            .item-details {
                padding: 16px;
            }
            
            .cart-item {
                padding: 16px 0;
            }
            
            .order-card {
                padding: 16px;
            }
            
            .form-actions {
                flex-direction: column;
            }
            
            .contact-option {
                flex-direction: column;
                text-align: center;
                gap: 12px;
            }
            
            .contact-info {
                text-align: center;
            }
            
            .stars i {
                font-size: 1.7rem;
            }
        }
        
        /* Melhorias Mobile - Ajustes de toque */
        @media (hover: none) and (pointer: coarse) {
            .menu-item:hover .item-image img {
                transform: none;
            }
            
            .category-btn:hover {
                transform: none;
            }
            
            .btn:hover, .btn:focus {
                transform: none;
            }
            
            .stars i:hover {
                color: #ddd;
                transform: none;
            }
        }
    </style>
</head>
<body>
    <div id="connectionStatus" class="connection-status connected">
        ✅ Conectado
    </div>

    <header>
        <div class="container">
            <div class="header-content">
                <div class="logo">
                    <i class="fas fa-utensils" style="font-size: 1.8rem; color: var(--sesi-blue);"></i>
                    <h1>SESI Lanches</h1>
                </div>
                <div class="user-info">
                    <button class="dark-mode-toggle" id="dark-mode-toggle" title="Alternar modo escuro" aria-label="Alternar modo escuro">
                        <i class="fas fa-moon"></i>
                    </button>
                    <span id="user-name">Usuário</span>
                </div>
            </div>
        </div>
    </header>

    <main class="container">
        <!-- Tela de Boas-Vindas -->
        <section id="welcome-screen" class="screen active">
            <div class="welcome-content">
                <div class="welcome-text">
                    <h2>Bem-vindo ao SESI Lanches</h2>
                    <p>Faça seus pedidos online e evite filas na cantina! Delivery rápido e fácil.</p>
                    <div class="welcome-buttons">
                        <button class="btn btn-primary" id="login-btn-welcome">
                            <i class="fas fa-sign-in-alt"></i>
                            Fazer Login
                        </button>
                        <button class="btn btn-secondary" id="register-btn-welcome">
                            <i class="fas fa-user-plus"></i>
                            Cadastrar-se
                        </button>
                    </div>
                </div>
                <div class="welcome-image">
                    <img src="https://images.unsplash.com/photo-1571091718767-18b5b1457add?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1000&q=80" alt="Lanche SESI - Sistema de pedidos online">
                </div>
            </div>
        </section>

        <!-- Tela de Login -->
        <section id="login-screen" class="screen">
            <div class="login-form">
                <h2>Login</h2>
                <div class="form-group">
                    <label for="matricula">Matrícula</label>
                    <input type="text" id="matricula" placeholder="Digite sua matrícula" aria-label="Matrícula">
                </div>
                <div class="form-group">
                    <label for="password">Senha</label>
                    <input type="password" id="password" placeholder="Digite sua senha" aria-label="Senha">
                </div>
                <button class="btn btn-primary" id="login-btn">
                    <i class="fas fa-sign-in-alt"></i>
                    Entrar
                </button>
                <p class="form-switch">Não tem conta? <a href="#" id="go-to-register">Cadastre-se</a></p>
            </div>
        </section>

        <!-- Tela de Cadastro -->
        <section id="register-screen" class="screen">
            <div class="register-form">
                <h2>Cadastro</h2>
                <div class="form-group">
                    <label for="reg-name">Nome Completo</label>
                    <input type="text" id="reg-name" placeholder="Digite seu nome completo" aria-label="Nome completo">
                </div>
                <div class="form-group">
                    <label for="reg-matricula">Matrícula</label>
                    <input type="text" id="reg-matricula" placeholder="Digite sua matrícula" aria-label="Matrícula">
                </div>
                <div class="form-group">
                    <label for="reg-turma">Turma</label>
                    <input type="text" id="reg-turma" placeholder="Ex: 3º Ano A" aria-label="Turma">
                </div>
                <div class="form-group">
                    <label for="reg-password">Senha</label>
                    <input type="password" id="reg-password" placeholder="Crie uma senha" aria-label="Senha">
                </div>
                <div class="form-group">
                    <label for="reg-confirm-password">Confirmar Senha</label>
                    <input type="password" id="reg-confirm-password" placeholder="Confirme sua senha" aria-label="Confirmar senha">
                </div>
                <button class="btn btn-primary" id="register-btn">
                    <i class="fas fa-user-plus"></i>
                    Cadastrar
                </button>
                <p class="form-switch">Já tem conta? <a href="#" id="go-to-login">Faça login</a></p>
            </div>
        </section>

        <!-- Tela Principal com Menu -->
        <section id="main-screen" class="screen">
            <div class="menu-header">
                <h2>Cardápio</h2>
                <div class="menu-actions">
                    <button class="btn btn-outline" id="order-history-btn" title="Ver meus pedidos">
                        <i class="fas fa-history"></i>
                    </button>
                    <button class="btn btn-primary" id="cart-btn" title="Ver carrinho">
                        <i class="fas fa-shopping-cart"></i>
                        <span id="cart-count">0</span>
                    </button>
                </div>
            </div>
            
            <div class="search-filter-container">
                <div class="search-box">
                    <input type="text" id="search-input" placeholder="Buscar lanche, bebida..." aria-label="Buscar produtos">
                    <i class="fas fa-search"></i>
                </div>
                <div class="price-filter">
                    <label for="price-filter">Preço:</label>
                    <select id="price-filter" aria-label="Filtrar por preço">
                        <option value="all">Todos</option>
                        <option value="0-10">Até R$ 10</option>
                        <option value="10-20">R$ 10-20</option>
                        <option value="20-30">R$ 20-30</option>
                        <option value="30+">Acima R$ 30</option>
                    </select>
                </div>
            </div>
            
            <div class="menu-categories">
                <button class="category-btn active" data-category="all">Todos</button>
                <button class="category-btn" data-category="lanches">Lanches</button>
                <button class="category-btn" data-category="bebidas">Bebidas</button>
                <button class="category-btn" data-category="sobremesas">Sobremesas</button>
            </div>
            
            <div class="menu-items" id="menu-items">
                <!-- Itens do menu serão carregados via JavaScript -->
            </div>
        </section>

        <!-- Tela do Perfil - NOVA -->
        <section id="profile-screen" class="screen">
            <div class="profile-header">
                <div class="profile-avatar" id="profile-avatar">
                    <!-- Avatar será carregado dinamicamente -->
                </div>
                <div class="profile-info">
                    <h2 id="profile-name">Nome do Usuário</h2>
                    <p id="profile-matricula">Matrícula: 000000</p>
                    <p id="profile-turma">Turma: 3º Ano A</p>
                </div>
            </div>
            
            <div class="profile-stats">
                <div class="stat-card">
                    <div class="stat-number" id="total-orders">0</div>
                    <div class="stat-label">Pedidos</div>
                </div>
                <div class="stat-card">
                    <div class="stat-number" id="total-spent">R$ 0</div>
                    <div class="stat-label">Gasto Total</div>
                </div>
                <div class="stat-card">
                    <div class="stat-number" id="favorite-category">-</div>
                    <div class="stat-label">Categoria Favorita</div>
                </div>
            </div>
            
            <div class="profile-actions">
                <button class="profile-action-btn" id="edit-profile-btn">
                    <i class="fas fa-user-edit"></i>
                    <span>Editar Perfil</span>
                </button>
                <button class="profile-action-btn" id="order-history-profile-btn">
                    <i class="fas fa-history"></i>
                    <span>Histórico de Pedidos</span>
                </button>
                <button class="profile-action-btn" id="favorites-btn">
                    <i class="fas fa-heart"></i>
                    <span>Favoritos</span>
                </button>
                <button class="profile-action-btn" id="notifications-btn">
                    <i class="fas fa-bell"></i>
                    <span>Notificações</span>
                    <span class="nav-badge" id="notification-badge" style="display: none;"></span>
                </button>
                <button class="profile-action-btn" id="help-btn">
                    <i class="fas fa-question-circle"></i>
                    <span>Ajuda & Suporte</span>
                </button>
            </div>
            
            <button class="logout-btn" id="logout-btn">
                <i class="fas fa-sign-out-alt"></i>
                Sair da Conta
            </button>
        </section>

        <!-- Tela de Editar Perfil - NOVA -->
        <section id="edit-profile-screen" class="screen">
            <div class="edit-profile-header">
                <h2>Editar Perfil</h2>
                <button class="btn btn-secondary" id="back-to-profile-btn">
                    <i class="fas fa-arrow-left"></i>
                    Voltar
                </button>
            </div>
            
            <div class="edit-profile-form">
                <div class="avatar-upload">
                    <div class="avatar-preview" id="avatar-preview">
                        <!-- Preview do avatar será carregado dinamicamente -->
                    </div>
                    <input type="file" id="avatar-input" accept="image/*" style="display: none;">
                    <button class="avatar-upload-btn" id="avatar-upload-btn">
                        <i class="fas fa-camera"></i>
                        Alterar Foto
                    </button>
                </div>
                
                <div class="form-group">
                    <label for="edit-name">Nome Completo</label>
                    <input type="text" id="edit-name" placeholder="Digite seu nome completo" aria-label="Nome completo">
                </div>
                
                <div class="form-group">
                    <label for="edit-matricula">Matrícula</label>
                    <input type="text" id="edit-matricula" placeholder="Digite sua matrícula" aria-label="Matrícula" readonly>
                    <small style="color: #666; font-size: 0.8rem; margin-top: 5px; display: block;">A matrícula não pode ser alterada</small>
                </div>
                
                <div class="form-group">
                    <label for="edit-turma">Turma</label>
                    <input type="text" id="edit-turma" placeholder="Ex: 3º Ano A" aria-label="Turma">
                </div>
                
                <div class="form-group">
                    <label for="edit-email">E-mail</label>
                    <input type="email" id="edit-email" placeholder="Digite seu e-mail" aria-label="E-mail">
                </div>
                
                <div class="form-group">
                    <label for="edit-phone">Telefone</label>
                    <input type="tel" id="edit-phone" placeholder="(11) 99999-9999" aria-label="Telefone">
                </div>
                
                <div class="password-change">
                    <h3>Alterar Senha</h3>
                    
                    <div class="form-group">
                        <label for="current-password">Senha Atual</label>
                        <input type="password" id="current-password" placeholder="Digite sua senha atual" aria-label="Senha atual">
                    </div>
                    
                    <div class="form-group">
                        <label for="new-password">Nova Senha</label>
                        <input type="password" id="new-password" placeholder="Digite a nova senha" aria-label="Nova senha">
                    </div>
                    
                    <div class="form-group">
                        <label for="confirm-new-password">Confirmar Nova Senha</label>
                        <input type="password" id="confirm-new-password" placeholder="Confirme a nova senha" aria-label="Confirmar nova senha">
                    </div>
                </div>
                
                <div class="form-actions">
                    <button class="btn btn-secondary" id="cancel-edit-btn">
                        Cancelar
                    </button>
                    <button class="btn btn-primary" id="save-profile-btn">
                        <i class="fas fa-save"></i>
                        Salvar Alterações
                    </button>
                </div>
            </div>
        </section>

        <!-- Tela do Histórico de Pedidos -->
        <section id="order-history-screen" class="screen">
            <div class="order-history-header">
                <h2>Meus Pedidos</h2>
                <button class="btn btn-secondary" id="back-to-menu-from-history">
                    <i class="fas fa-arrow-left"></i>
                    Voltar
                </button>
            </div>
            
            <div class="order-history-list" id="order-history-list">
                <!-- Pedidos serão carregados via JavaScript -->
            </div>
        </section>

        <!-- Tela de Favoritos - NOVA -->
        <section id="favorites-screen" class="screen">
            <div class="favorites-header">
                <h2>Meus Favoritos</h2>
                <button class="btn btn-secondary" id="back-from-favorites-btn">
                    <i class="fas fa-arrow-left"></i>
                    Voltar
                </button>
            </div>
            
            <div class="menu-items" id="favorites-items">
                <!-- Itens favoritos serão carregados via JavaScript -->
            </div>
        </section>

        <!-- Tela de Notificações - NOVA -->
        <section id="notifications-screen" class="screen">
            <div class="notifications-header">
                <h2>Notificações</h2>
                <button class="btn btn-secondary" id="back-from-notifications-btn">
                    <i class="fas fa-arrow-left"></i>
                    Voltar
                </button>
            </div>
            
            <div class="notifications-list" id="notifications-list">
                <!-- Notificações serão carregadas via JavaScript -->
            </div>
        </section>

        <!-- Tela de Ajuda & Suporte - NOVA -->
        <section id="help-support-screen" class="screen">
            <div class="help-header">
                <h2>Ajuda & Suporte</h2>
                <button class="btn btn-secondary" id="back-from-help-btn">
                    <i class="fas fa-arrow-left"></i>
                    Voltar
                </button>
            </div>
            
            <div class="help-content">
                <!-- Seção de FAQ -->
                <div class="help-section">
                    <h3><i class="fas fa-question-circle"></i> Perguntas Frequentes</h3>
                    <div class="faq-list" id="faq-list">
                        <!-- FAQ será carregado via JavaScript -->
                    </div>
                </div>
                
                <!-- Seção de Contato -->
                <div class="help-section">
                    <h3><i class="fas fa-headset"></i> Fale Conosco</h3>
                    <div class="contact-options">
                        <div class="contact-option">
                            <div class="contact-icon">
                                <i class="fas fa-phone"></i>
                            </div>
                            <div class="contact-info">
                                <h4>Telefone</h4>
                                <p>(11) 1234-5678</p>
                                <small>Segunda a Sexta, 8h às 17h</small>
                            </div>
                            <button class="btn btn-outline contact-btn" data-action="call">
                                <i class="fas fa-phone"></i>
                                Ligar
                            </button>
                        </div>
                        
                        <div class="contact-option">
                            <div class="contact-icon">
                                <i class="fas fa-envelope"></i>
                            </div>
                            <div class="contact-info">
                                <h4>E-mail</h4>
                                <p>suporte@sesilanches.com</p>
                                <small>Respondemos em até 24h</small>
                            </div>
                            <button class="btn btn-outline contact-btn" data-action="email">
                                <i class="fas fa-envelope"></i>
                                E-mail
                            </button>
                        </div>
                        
                        <div class="contact-option">
                            <div class="contact-icon">
                                <i class="fas fa-comments"></i>
                            </div>
                            <div class="contact-info">
                                <h4>WhatsApp</h4>
                                <p>(11) 98765-4321</p>
                                <small>Atendimento rápido</small>
                            </div>
                            <button class="btn btn-outline contact-btn" data-action="whatsapp">
                                <i class="fab fa-whatsapp"></i>
                                WhatsApp
                            </button>
                        </div>
                    </div>
                </div>
                
                <!-- Seção de Informações do App -->
                <div class="help-section">
                    <h3><i class="fas fa-info-circle"></i> Informações do Aplicativo</h3>
                    <div class="app-info">
                        <div class="info-item">
                            <span>Versão</span>
                            <span>2.1.0</span>
                        </div>
                        <div class="info-item">
                            <span>Última Atualização</span>
                            <span>15/03/2024</span>
                        </div>
                        <div class="info-item">
                            <span>Desenvolvedor</span>
                            <span>SESI Educação</span>
                        </div>
                    </div>
                </div>
                
                <!-- Seção de Feedback -->
                <div class="help-section">
                    <h3><i class="fas fa-star"></i> Avalie o Aplicativo</h3>
                    <p>Gostou do SESI Lanches? Deixe sua avaliação!</p>
                    <div class="rating-section">
                        <div class="stars">
                            <i class="fas fa-star" data-rating="1"></i>
                            <i class="fas fa-star" data-rating="2"></i>
                            <i class="fas fa-star" data-rating="3"></i>
                            <i class="fas fa-star" data-rating="4"></i>
                            <i class="fas fa-star" data-rating="5"></i>
                        </div>
                        <button class="btn btn-primary" id="submit-rating" disabled>
                            <i class="fas fa-paper-plane"></i>
                            Enviar Avaliação
                        </button>
                    </div>
                </div>
            </div>
        </section>

        <!-- Tela do Carrinho -->
        <section id="cart-screen" class="screen">
            <h2>Meu Carrinho</h2>
            
            <div class="cart-actions">
                <button class="btn empty-cart-btn" id="empty-cart-btn" style="display: none;">
                    <i class="fas fa-trash"></i>
                    Esvaziar
                </button>
            </div>
            
            <div class="cart-items" id="cart-items">
                <!-- Itens do carrinho serão carregados via JavaScript -->
            </div>
            
            <div class="cart-total">
                Total: R$ <span id="cart-total-value">0,00</span>
            </div>
            
            <div class="nav-buttons">
                <button class="btn btn-secondary" id="back-to-menu-btn">
                    <i class="fas fa-arrow-left"></i>
                    Continuar Comprando
                </button>
                <button class="btn btn-primary" id="checkout-btn">
                    <i class="fas fa-credit-card"></i>
                    Finalizar Pedido
                </button>
            </div>
        </section>

        <!-- Tela de Pagamento -->
        <section id="payment-screen" class="screen">
            <h2>Pagamento</h2>
            
            <div class="confirmation-details">
                <h3>Resumo do Pedido</h3>
                <div class="confirmation-item" style="font-weight: bold; border-bottom: 2px solid var(--sesi-blue); padding-bottom: 10px; margin-bottom: 15px; color: var(--sesi-blue);">
                    <span>Item</span>
                    <span>Subtotal</span>
                </div>
                <div id="order-summary">
                    <!-- Resumo do pedido será carregado via JavaScript -->
                </div>
                <div class="confirmation-item" style="font-weight: bold; border-top: 2px solid var(--sesi-blue); padding-top: 15px; margin-top: 15px; font-size: 1.1rem; color: var(--sesi-red);">
                    <strong>Total:</strong>
                    <strong>R$ <span id="order-total">0,00</span></strong>
                </div>
            </div>
            
            <h3>Escolha a forma de pagamento:</h3>
            
            <div class="payment-options">
                <div class="payment-option" data-method="pix">
                    <div class="payment-option-icon">
                        <i class="fas fa-qrcode"></i>
                    </div>
                    <div class="payment-option-content">
                        <h3>PIX</h3>
                        <p>Pagamento instantâneo via QR Code</p>
                    </div>
                    <div class="payment-checkmark">
                        <i class="fas fa-check"></i>
                    </div>
                </div>
                
                <div class="payment-option" data-method="dinheiro">
                    <div class="payment-option-icon">
                        <i class="fas fa-money-bill-wave"></i>
                    </div>
                    <div class="payment-option-content">
                        <h3>Dinheiro</h3>
                        <p>Pague em dinheiro na retirada</p>
                    </div>
                    <div class="payment-checkmark">
                        <i class="fas fa-check"></i>
                    </div>
                </div>
                
                <div class="payment-option" data-method="cartao">
                    <div class="payment-option-icon">
                        <i class="fas fa-credit-card"></i>
                    </div>
                    <div class="payment-option-content">
                        <h3>Cartão</h3>
                        <p>Cartão de crédito/débito na retirada</p>
                    </div>
                    <div class="payment-checkmark">
                        <i class="fas fa-check"></i>
                    </div>
                </div>
            </div>
            
            <!-- Área do QR Code PIX -->
            <div class="qr-code-container" id="pix-container" style="display: none;">
                <h3>Pagamento via PIX</h3>
                <p>Escaneie o QR Code abaixo com seu app bancário:</p>
                <div class="qr-code" id="pix-qr-code">
                    <i class="fas fa-qrcode" style="font-size: 4rem; color: #ccc;"></i>
                </div>
                <p>Ou copie o código PIX abaixo:</p>
                <div class="pix-info">
                    <p><strong>Chave PIX:</strong> sesilanches@sesi.com.br</p>
                    <p><strong>Valor:</strong> R$ <span id="pix-value">0,00</span></p>
                    <p><strong>Válido por:</strong> 30 minutos</p>
                </div>
            </div>
            
            <div class="nav-buttons">
                <button class="btn btn-secondary" id="back-to-cart-btn">
                    <i class="fas fa-arrow-left"></i>
                    Voltar ao Carrinho
                </button>
                <button class="btn btn-primary" id="confirm-payment-btn" disabled>
                    <i class="fas fa-check"></i>
                    Confirmar Pedido
                </button>
            </div>
        </section>

        <!-- Tela de Confirmação -->
        <section id="confirmation-screen" class="screen">
            <div style="text-align: center; margin-bottom: 25px;">
                <i class="fas fa-check-circle" style="font-size: 4rem; color: green; margin-bottom: 15px;"></i>
                <h2>Pedido Confirmado!</h2>
                <p>Seu pedido foi realizado com sucesso</p>
            </div>
            
            <div class="confirmation-details">
                <h3>Detalhes do Pedido</h3>
                <div id="order-details">
                    <!-- Detalhes do pedido serão carregados via JavaScript -->
                </div>
                <div class="confirmation-item">
                    <strong>Status do Pagamento:</strong>
                    <strong id="payment-status">Pago</strong>
                </div>
                <div class="confirmation-item">
                    <strong>Número do Pedido:</strong>
                    <strong id="order-number">#0001</strong>
                </div>
                <div class="confirmation-item">
                    <strong>Previsão de Entrega:</strong>
                    <strong>15-20 minutos</strong>
                </div>
            </div>
            
            <div class="order-qr-code">
                <h3>QR Code para Retirada</h3>
                <p>Apresente este QR Code na cantina para retirar seu pedido:</p>
                <div class="qr-code" id="order-qr-code">
                    <i class="fas fa-qrcode" style="font-size: 4rem; color: #ccc;"></i>
                </div>
            </div>
            
            <div class="nav-buttons" style="justify-content: center;">
                <button class="btn btn-primary" id="new-order-btn">
                    <i class="fas fa-plus"></i>
                    Fazer Novo Pedido
                </button>
            </div>
        </section>
    </main>

    <!-- Bottom Navigation -->
    <nav class="bottom-nav" id="bottom-nav" style="display: none;" aria-label="Navegação principal">
        <a href="#" class="nav-item active" data-screen="main" aria-label="Início" aria-current="page">
            <i class="fas fa-home"></i>
            <span>Início</span>
        </a>
        <a href="#" class="nav-item" data-screen="order-history" aria-label="Meus Pedidos">
            <i class="fas fa-history"></i>
            <span>Pedidos</span>
        </a>
        <a href="#" class="nav-item" data-screen="cart" aria-label="Carrinho de Compras">
            <i class="fas fa-shopping-cart"></i>
            <span>Carrinho</span>
            <span class="nav-badge" id="nav-cart-count" style="display: none;" aria-live="polite">0</span>
        </a>
        <a href="#" class="nav-item" data-screen="profile" aria-label="Meu Perfil">
            <i class="fas fa-user"></i>
            <span>Perfil</span>
        </a>
    </nav>

    <script>
        // 🔥 CONFIGURAÇÃO DO FIREBASE
        const firebaseConfig = {
            apiKey: "AIzaSyAeGMnPWzpRWqIrMXdHmcXrzJpwDYbM94E",
            authDomain: "senai-cantina.firebaseapp.com",
            projectId: "senai-cantina",
            storageBucket: "senai-cantina.firebasestorage.app",
            messagingSenderId: "1011235775937",
            appId: "1:1011235775937:web:ad34fb2a8fc9465dcdfb40"
        };

        // Inicializar Firebase
        let db;
        try {
            firebase.initializeApp(firebaseConfig);
            db = firebase.firestore();
            console.log('✅ Firebase conectado com sucesso!');
            
            firebase.firestore().enablePersistence()
                .then(() => console.log('📱 Persistência ativada'))
                .catch(err => console.log('❌ Persistência não suportada:', err));
                
        } catch (error) {
            console.error('❌ Erro ao conectar com Firebase:', error);
            document.getElementById('connectionStatus').className = 'connection-status disconnected';
            document.getElementById('connectionStatus').textContent = '❌ Offline';
        }

        // Dados de exemplo com MUITOS lanches, bebidas e sobremesas
        const menuItems = [
            // ========== LANCHES ==========
            {
                id: 1,
                name: "X-Burger Clássico",
                description: "Pão, hambúrguer, queijo, alface e tomate",
                ingredients: "Pão de hambúrguer, carne 90g, queijo prato, alface, tomate",
                price: 12.90,
                category: "lanches",
                time: "10-15 min",
                image: "https://images.unsplash.com/photo-1568901346375-23c9450c58cd?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=500&q=80"
            },
            {
                id: 2,
                name: "X-Salada Premium",
                description: "Pão, hambúrguer, queijo, presunto, alface e tomate",
                ingredients: "Pão de hambúrguer, carne 90g, queijo prato, presunto, alface, tomate",
                price: 15.90,
                category: "lanches",
                time: "10-15 min",
                image: "https://images.unsplash.com/photo-1572802419224-296b0aeee0d9?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=500&q=80"
            },
            {
                id: 3,
                name: "X-Bacon Especial",
                description: "Pão, hambúrguer, queijo, bacon, alface e tomate",
                ingredients: "Pão de hambúrguer, carne 90g, queijo prato, bacon, alface, tomate",
                price: 18.90,
                category: "lanches",
                time: "10-15 min",
                image: "https://images.unsplash.com/photo-1553979459-d2229ba7433c?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=500&q=80"
            },
            {
                id: 4,
                name: "X-Tudo Completo",
                description: "Pão, 2 hambúrgueres, queijo, presunto, bacon, ovo, alface e tomate",
                ingredients: "Pão de hambúrguer, 2 carnes 90g, queijo prato, presunto, bacon, ovo, alface, tomate",
                price: 22.90,
                category: "lanches",
                time: "15-20 min",
                image: "https://images.unsplash.com/photo-1586190848861-99aa4a171e90?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=500&q=80"
            },
            {
                id: 5,
                name: "X-Frango Grelhado",
                description: "Pão, filé de frango grelhado, queijo, alface e tomate",
                ingredients: "Pão de hambúrguer, filé de frango grelhado, queijo prato, alface, tomate",
                price: 16.90,
                category: "lanches",
                time: "12-15 min",
                image: "https://images.unsplash.com/photo-1594212699903-ec8a3eca50f5?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=500&q=80"
            },
            {
                id: 6,
                name: "X-Calabresa",
                description: "Pão, calabresa fatiada, queijo, alface e tomate",
                ingredients: "Pão de hambúrguer, calabresa fatiada, queijo prato, alface, tomate",
                price: 15.50,
                category: "lanches",
                time: "10-15 min",
                image: "https://images.unsplash.com/photo-1551504734-5ee1c4a1479b?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=500&q=80"
            },
            {
                id: 7,
                name: "Cheeseburger Duplo",
                description: "Pão, 2 hambúrgueres, queijo cheddar",
                ingredients: "Pão de hambúrguer, 2 carnes 90g, queijo cheddar",
                price: 19.90,
                category: "lanches",
                time: "12-15 min",
                image: "https://images.unsplash.com/photo-1572802419224-296b0aeee0d9?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=500&q=80"
            },
            {
                id: 8,
                name: "Frango Crispy",
                description: "Pão, filé de frango empanado, alface e maionese",
                ingredients: "Pão de hambúrguer, filé de frango empanado, alface, maionese",
                price: 17.90,
                category: "lanches",
                time: "12-15 min",
                image: "https://images.unsplash.com/photo-1606755962773-d324e74532a0?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=500&q=80"
            },
            {
                id: 9,
                name: "Misto Quente",
                description: "Pão, queijo e presunto grelhado",
                ingredients: "Pão de forma, queijo prato, presunto",
                price: 8.50,
                category: "lanches",
                time: "5-8 min",
                image: "https://images.unsplash.com/photo-1481070555726-e2fe83566d6b?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=500&q=80"
            },
            {
                id: 10,
                name: "Cachorro-Quente",
                description: "Pão, salsicha, purê de batata, milho, ervilha e batata palha",
                ingredients: "Pão de cachorro-quente, salsicha, purê de batata, milho, ervilha, batata palha",
                price: 10.90,
                category: "lanches",
                time: "8-12 min",
                image: "https://images.unsplash.com/photo-1612392061787-2d078b3e573c?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=500&q=80"
            },

            // ========== BEBIDAS ==========
            {
                id: 11,
                name: "Refrigerante Lata",
                description: "Lata 350ml - Coca-Cola, Guaraná ou Fanta",
                ingredients: "Refrigerante de cola, laranja ou guaraná",
                price: 5.00,
                category: "bebidas",
                time: "Imediato",
                image: "https://images.unsplash.com/photo-1622483767028-3f66f32aef97?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=500&q=80"
            },
            {
                id: 12,
                name: "Suco Natural 300ml",
                description: "Suco natural de laranja, limão ou maracujá",
                ingredients: "Suco de frutas natural, sem conservantes",
                price: 6.50,
                category: "bebidas",
                time: "3-5 min",
                image: "https://images.unsplash.com/photo-1621506289937-a8e4df240d0b?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=500&q=80"
            },
            {
                id: 13,
                name: "Água Mineral 500ml",
                description: "Água mineral sem gás",
                ingredients: "Água mineral natural",
                price: 3.50,
                category: "bebidas",
                time: "Imediato",
                image: "https://images.unsplash.com/photo-1548839140-29a749e1cf4d?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=500&q=80"
            },
            {
                id: 14,
                name: "Milkshake 400ml",
                description: "Milkshake de chocolate, morango ou baunilha",
                ingredients: "Sorvete, leite, calda de chocolate, morango ou baunilha",
                price: 12.90,
                category: "bebidas",
                time: "5-8 min",
                image: "https://images.unsplash.com/photo-1577803645773-f96470509666?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=500&q=80"
            },
            {
                id: 15,
                name: "Chá Gelado 500ml",
                description: "Chá gelado sabor pêssego ou limão",
                ingredients: "Chá preto, sabor pêssego ou limão",
                price: 6.00,
                category: "bebidas",
                time: "Imediato",
                image: "https://images.unsplash.com/photo-1556679343-c7306c1976bc?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=500&q=80"
            },
            {
                id: 16,
                name: "Refrigerante 600ml",
                description: "Garrafa 600ml - Coca-Cola, Guaraná ou Fanta",
                ingredients: "Refrigerante de cola, laranja ou guaraná",
                price: 8.00,
                category: "bebidas",
                time: "Imediato",
                image: "https://images.unsplash.com/photo-1624555130581-1cd9f8f00323?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=500&q=80"
            },
            {
                id: 17,
                name: "Suco de Uva 500ml",
                description: "Suco integral de uva",
                ingredients: "Suco de uva integral, sem conservantes",
                price: 7.50,
                category: "bebidas",
                time: "Imediato",
                image: "https://images.unsplash.com/photo-1621506289937-a8e4df240d0b?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=500&q=80"
            },
            {
                id: 18,
                name: "Água com Gás 500ml",
                description: "Água mineral com gás",
                ingredients: "Água mineral gaseificada",
                price: 4.00,
                category: "bebidas",
                time: "Imediato",
                image: "https://images.unsplash.com/photo-1548839140-29a749e1cf4d?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=500&q=80"
            },
            {
                id: 19,
                name: "Café Expresso",
                description: "Café expresso tradicional",
                ingredients: "Café moído na hora",
                price: 4.50,
                category: "bebidas",
                time: "3-5 min",
                image: "https://images.unsplash.com/photo-1572442388796-11668a67e53d?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=500&q=80"
            },
            {
                id: 20,
                name: "Capuccino",
                description: "Capuccino cremoso com chocolate",
                ingredients: "Café, leite vaporizado, chocolate",
                price: 8.50,
                category: "bebidas",
                time: "5-8 min",
                image: "https://images.unsplash.com/photo-1572442388796-11668a67e53d?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=500&q=80"
            },

            // ========== SOBREMESAS ==========
            {
                id: 21,
                name: "Brownie de Chocolate",
                description: "Brownie de chocolate com nozes",
                ingredients: "Chocolate, manteiga, açúcar, farinha, nozes",
                price: 8.90,
                category: "sobremesas",
                time: "Imediato",
                image: "https://images.unsplash.com/photo-1564355808539-22fda35bed7e?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=500&q=80"
            },
            {
                id: 22,
                name: "Pudim de Leite",
                description: "Pudim de leite condensado tradicional",
                ingredients: "Leite condensado, leite, ovos, açúcar",
                price: 7.50,
                category: "sobremesas",
                time: "Imediato",
                image: "https://images.unsplash.com/photo-1586444248902-2f64eddc13df?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=500&q=80"
            },
            {
                id: 23,
                name: "Bolo de Pote",
                description: "Bolo de chocolate com recheio de brigadeiro",
                ingredients: "Farinha, chocolate, leite condensado, creme de leite",
                price: 9.90,
                category: "sobremesas",
                time: "Imediato",
                image: "https://images.unsplash.com/photo-1578985545062-69928b1d9587?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=500&q=80"
            },
            {
                id: 24,
                name: "Sorvete 2 Bolas",
                description: "Sorvete na casquinha - chocolate, morango ou flocos",
                ingredients: "Sorvete à base de leite",
                price: 6.50,
                category: "sobremesas",
                time: "Imediato",
                image: "https://images.unsplash.com/photo-1563805042-7684c019e1cb?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=500&q=80"
            },
            {
                id: 25,
                name: "Torta de Limão",
                description: "Fatia de torta de limão com merengue",
                ingredients: "Biscoito, manteiga, limão, leite condensado, claras",
                price: 8.50,
                category: "sobremesas",
                time: "Imediato",
                image: "https://images.unsplash.com/photo-1488477181946-6428a0291777?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=500&q=80"
            },
            {
                id: 26,
                name: "Brigadeiro",
                description: "Brigadeiro tradicional 4 unidades",
                ingredients: "Leite condensado, chocolate, manteiga",
                price: 5.00,
                category: "sobremesas",
                time: "Imediato",
                image: "https://images.unsplash.com/photo-1586444248902-2f64eddc13df?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=500&q=80"
            },
            {
                id: 27,
                name: "Cookie de Chocolate",
                description: "Cookie crocante com gotas de chocolate",
                ingredients: "Farinha, manteiga, açúcar, chocolate",
                price: 4.50,
                category: "sobremesas",
                time: "Imediato",
                image: "https://images.unsplash.com/photo-1558961363-fa8fdf82db35?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=500&q=80"
            },
            {
                id: 28,
                name: "Mousse de Maracujá",
                description: "Mousse leve de maracujá",
                ingredients: "Maracujá, creme de leite, leite condensado",
                price: 7.00,
                category: "sobremesas",
                time: "Imediato",
                image: "https://images.unsplash.com/photo-1570197788417-0e82375c9371?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=500&q=80"
            },
            {
                id: 29,
                name: "Cheesecake de Morango",
                description: "Fatia de cheesecake com calda de morango",
                ingredients: "Cream cheese, biscoito, morango, açúcar",
                price: 10.90,
                category: "sobremesas",
                time: "Imediato",
                image: "https://images.unsplash.com/photo-1567306301408-9b74779a11af?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=500&q=80"
            },
            {
                id: 30,
                name: "Donut Chocolate",
                description: "Donut coberto com chocolate",
                ingredients: "Farinha, açúcar, chocolate, fermento",
                price: 6.00,
                category: "sobremesas",
                time: "Imediato",
                image: "https://images.unsplash.com/photo-1551106652-a5bcf4b29ab6?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=500&q=80"
            }
        ];

        // Dados do FAQ
        const faqData = [
            {
                question: "Como faço para fazer um pedido?",
                answer: "Para fazer um pedido, acesse o cardápio, selecione os itens desejados e adicione ao carrinho. Depois, finalize o pedido escolhendo a forma de pagamento."
            },
            {
                question: "Quais formas de pagamento são aceitas?",
                answer: "Aceitamos PIX, dinheiro na retirada e cartão de crédito/débito na retirada. O pagamento via PIX é processado instantaneamente."
            },
            {
                question: "Quanto tempo leva para o pedido ficar pronto?",
                answer: "O tempo de preparo varia de 10 a 20 minutos, dependendo do pedido. Você pode acompanhar o status na tela de confirmação."
            },
            {
                question: "Posso cancelar meu pedido?",
                answer: "Pedidos podem ser cancelados apenas se ainda não foram iniciados pela cozinha. Entre em contato conosco imediatamente se precisar cancelar."
            },
            {
                question: "Como funciona o sistema de QR Code?",
                answer: "Após confirmar o pedido, um QR Code único é gerado. Apresente este código na cantina para retirar seu pedido de forma rápida e segura."
            },
            {
                question: "O aplicativo funciona offline?",
                answer: "Sim! O aplicativo salva seus dados localmente e sincroniza quando a conexão é restaurada. Você pode fazer pedidos mesmo sem internet."
            }
        ];

        // Estado da aplicação
        let currentUser = null;
        let cart = JSON.parse(localStorage.getItem('sesiCart')) || [];
        let currentOrder = null;
        let selectedPaymentMethod = null;
        let users = JSON.parse(localStorage.getItem('sesiUsers')) || [];
        let isDarkMode = localStorage.getItem('darkMode') === 'true';
        let currentScreen = 'welcome';
        let favorites = JSON.parse(localStorage.getItem('sesiFavorites')) || [];
        let notifications = JSON.parse(localStorage.getItem('sesiNotifications')) || [];

        // Elementos DOM
        const screens = {
            welcome: document.getElementById('welcome-screen'),
            login: document.getElementById('login-screen'),
            register: document.getElementById('register-screen'),
            main: document.getElementById('main-screen'),
            profile: document.getElementById('profile-screen'),
            editProfile: document.getElementById('edit-profile-screen'),
            orderHistory: document.getElementById('order-history-screen'),
            favorites: document.getElementById('favorites-screen'),
            notifications: document.getElementById('notifications-screen'),
            helpSupport: document.getElementById('help-support-screen'),
            cart: document.getElementById('cart-screen'),
            payment: document.getElementById('payment-screen'),
            confirmation: document.getElementById('confirmation-screen')
        };

        // Funções de navegação
        function showScreen(screenName, direction = 'fade') {
            Object.values(screens).forEach(screen => {
                screen.classList.remove('active');
            });
            
            if (direction === 'left') {
                screens[screenName].classList.add('swipe-left');
            } else if (direction === 'right') {
                screens[screenName].classList.add('swipe-right');
            }
            
            screens[screenName].classList.add('active');
            currentScreen = screenName;
            
            if (currentUser && screenName !== 'welcome' && screenName !== 'login' && screenName !== 'register') {
                document.getElementById('bottom-nav').style.display = 'flex';
                updateBottomNav(screenName);
            } else {
                document.getElementById('bottom-nav').style.display = 'none';
            }
            
            setTimeout(() => {
                screens[screenName].classList.remove('swipe-left', 'swipe-right');
            }, 400);
            
            window.scrollTo(0, 0);
        }

        // Atualizar navegação inferior
        function updateBottomNav(activeScreen) {
            document.querySelectorAll('.nav-item').forEach(item => {
                item.classList.remove('active');
                item.removeAttribute('aria-current');
            });
            
            const activeNavItem = document.querySelector(`.nav-item[data-screen="${activeScreen}"]`);
            if (activeNavItem) {
                activeNavItem.classList.add('active');
                activeNavItem.setAttribute('aria-current', 'page');
            }
        }

        // Inicialização
        document.addEventListener('DOMContentLoaded', function() {
            if (isDarkMode) {
                document.body.classList.add('dark-mode');
                document.getElementById('dark-mode-toggle').innerHTML = '<i class="fas fa-sun"></i>';
            }
            
            const savedUser = localStorage.getItem('currentUser');
            if (savedUser) {
                currentUser = JSON.parse(savedUser);
                document.getElementById('user-name').textContent = currentUser.name;
                showScreen('main');
                loadMenuItems();
                updateCartCount();
                updateNotificationBadge();
            } else {
                showScreen('welcome');
            }
            
            users = JSON.parse(localStorage.getItem('sesiUsers')) || [];
            favorites = JSON.parse(localStorage.getItem('sesiFavorites')) || [];
            notifications = JSON.parse(localStorage.getItem('sesiNotifications')) || [];
            
            // Se não houver notificações, criar algumas de exemplo
            if (notifications.length === 0) {
                notifications = [
                    {
                        id: 1,
                        title: "Bem-vindo ao SESI Lanches!",
                        content: "Agora você pode fazer seus pedidos online e evitar filas na cantina.",
                        time: new Date().toISOString(),
                        read: false
                    },
                    {
                        id: 2,
                        title: "Promoção Especial",
                        content: "Esta semana, todos os lanches estão com 10% de desconto!",
                        time: new Date(Date.now() - 24 * 60 * 60 * 1000).toISOString(),
                        read: false
                    }
                ];
                localStorage.setItem('sesiNotifications', JSON.stringify(notifications));
            }
            
            initializeEventListeners();
        });

        function initializeEventListeners() {
            // Navegação
            document.getElementById('login-btn-welcome').addEventListener('click', () => showScreen('login'));
            document.getElementById('register-btn-welcome').addEventListener('click', () => showScreen('register'));
            document.getElementById('login-btn').addEventListener('click', handleLogin);
            document.getElementById('register-btn').addEventListener('click', handleRegister);
            document.getElementById('go-to-register').addEventListener('click', (e) => {
                e.preventDefault();
                showScreen('register');
            });
            document.getElementById('go-to-login').addEventListener('click', (e) => {
                e.preventDefault();
                showScreen('login');
            });
            document.getElementById('cart-btn').addEventListener('click', () => {
                updateCartScreen();
                showScreen('cart', 'left');
            });
            document.getElementById('back-to-menu-btn').addEventListener('click', () => showScreen('main', 'right'));
            document.getElementById('checkout-btn').addEventListener('click', handleCheckout);
            document.getElementById('back-to-cart-btn').addEventListener('click', () => showScreen('cart', 'right'));
            document.getElementById('confirm-payment-btn').addEventListener('click', confirmPayment);
            document.getElementById('new-order-btn').addEventListener('click', startNewOrder);
            document.getElementById('empty-cart-btn').addEventListener('click', emptyCart);
            document.getElementById('order-history-btn').addEventListener('click', () => {
                loadOrderHistory();
                showScreen('orderHistory', 'left');
            });
            document.getElementById('back-to-menu-from-history').addEventListener('click', () => showScreen('main', 'right'));
            document.getElementById('dark-mode-toggle').addEventListener('click', toggleDarkMode);
            
            // Navegação inferior
            document.querySelectorAll('.nav-item').forEach(item => {
                item.addEventListener('click', function(e) {
                    e.preventDefault();
                    const screen = this.dataset.screen;
                    
                    if (screen === 'cart') {
                        updateCartScreen();
                    } else if (screen === 'order-history') {
                        loadOrderHistory();
                    } else if (screen === 'profile') {
                        loadProfileScreen();
                    }
                    
                    showScreen(screen, 'fade');
                });
            });
            
            // Perfil
            document.getElementById('edit-profile-btn').addEventListener('click', () => {
                loadEditProfileScreen();
                showScreen('editProfile', 'left');
            });
            document.getElementById('back-to-profile-btn').addEventListener('click', () => {
                loadProfileScreen();
                showScreen('profile', 'right');
            });
            document.getElementById('order-history-profile-btn').addEventListener('click', () => {
                loadOrderHistory();
                showScreen('orderHistory', 'left');
            });
            document.getElementById('favorites-btn').addEventListener('click', () => {
                loadFavoritesScreen();
                showScreen('favorites', 'left');
            });
            document.getElementById('notifications-btn').addEventListener('click', () => {
                loadNotificationsScreen();
                showScreen('notifications', 'left');
            });
            document.getElementById('help-btn').addEventListener('click', () => {
                loadHelpSupportScreen();
                showScreen('helpSupport', 'left');
            });
            document.getElementById('logout-btn').addEventListener('click', handleLogout);
            
            // Favoritos
            document.getElementById('back-from-favorites-btn').addEventListener('click', () => {
                loadProfileScreen();
                showScreen('profile', 'right');
            });
            
            // Notificações
            document.getElementById('back-from-notifications-btn').addEventListener('click', () => {
                loadProfileScreen();
                showScreen('profile', 'right');
            });
            
            // Ajuda & Suporte
            document.getElementById('back-from-help-btn').addEventListener('click', () => {
                loadProfileScreen();
                showScreen('profile', 'right');
            });
            
            // Editar Perfil
            document.getElementById('avatar-upload-btn').addEventListener('click', () => {
                document.getElementById('avatar-input').click();
            });
            document.getElementById('avatar-input').addEventListener('change', handleAvatarUpload);
            document.getElementById('cancel-edit-btn').addEventListener('click', () => {
                loadProfileScreen();
                showScreen('profile', 'right');
            });
            document.getElementById('save-profile-btn').addEventListener('click', saveProfileChanges);
            
            // Filtros de categoria
            document.querySelectorAll('.category-btn').forEach(btn => {
                btn.addEventListener('click', function() {
                    document.querySelectorAll('.category-btn').forEach(b => b.classList.remove('active'));
                    this.classList.add('active');
                    filterMenuItems(this.dataset.category);
                });
            });
            
            // Busca e filtros
            document.getElementById('search-input').addEventListener('input', debounce(filterMenuItems, 300));
            document.getElementById('price-filter').addEventListener('change', filterMenuItems);
            
            // Seleção de método de pagamento
            document.querySelectorAll('.payment-option').forEach(option => {
                option.addEventListener('click', function() {
                    document.querySelectorAll('.payment-option').forEach(o => o.classList.remove('selected'));
                    this.classList.add('selected');
                    selectedPaymentMethod = this.dataset.method;
                    
                    document.getElementById('confirm-payment-btn').disabled = false;
                    
                    if (selectedPaymentMethod === 'pix') {
                        document.getElementById('pix-container').style.display = 'block';
                        generatePixQRCode();
                    } else {
                        document.getElementById('pix-container').style.display = 'none';
                    }
                });
            });
            
            // Inicializar ajuda e suporte
            initializeHelpSupport();
        }

        // Inicializar funcionalidade de ajuda
        function initializeHelpSupport() {
            // Inicializar sistema de avaliação
            initializeRatingSystem();
            
            // Inicializar botões de contato
            initializeContactButtons();
        }

        // Carregar tela de ajuda e suporte
        function loadHelpSupportScreen() {
            loadFAQ();
        }

        // Carregar perguntas frequentes
        function loadFAQ() {
            const faqList = document.getElementById('faq-list');
            faqList.innerHTML = '';
            
            faqData.forEach((faq, index) => {
                const faqItem = document.createElement('div');
                faqItem.className = 'faq-item';
                faqItem.innerHTML = `
                    <div class="faq-question">
                        <span>${faq.question}</span>
                        <i class="fas fa-chevron-down"></i>
                    </div>
                    <div class="faq-answer">
                        <p>${faq.answer}</p>
                    </div>
                `;
                
                faqItem.addEventListener('click', function() {
                    this.classList.toggle('active');
                });
                
                faqList.appendChild(faqItem);
            });
        }

        // Inicializar sistema de avaliação
        function initializeRatingSystem() {
            const stars = document.querySelectorAll('.stars i');
            const submitBtn = document.getElementById('submit-rating');
            let selectedRating = 0;
            
            stars.forEach(star => {
                star.addEventListener('click', function() {
                    const rating = parseInt(this.dataset.rating);
                    selectedRating = rating;
                    
                    // Atualizar visual das estrelas
                    stars.forEach((s, index) => {
                        if (index < rating) {
                            s.classList.add('active');
                        } else {
                            s.classList.remove('active');
                        }
                    });
                    
                    // Habilitar botão de envio
                    submitBtn.disabled = false;
                });
                
                star.addEventListener('mouseover', function() {
                    const rating = parseInt(this.dataset.rating);
                    
                    stars.forEach((s, index) => {
                        if (index < rating) {
                            s.style.color = 'var(--sesi-yellow)';
                        }
                    });
                });
                
                star.addEventListener('mouseout', function() {
                    stars.forEach((s, index) => {
                        if (index >= selectedRating) {
                            s.style.color = '#ddd';
                        }
                    });
                });
            });
            
            // Evento de envio de avaliação
            submitBtn.addEventListener('click', function() {
                if (selectedRating > 0) {
                    showToast(`Obrigado pela sua avaliação de ${selectedRating} estrela(s)!`, 'success');
                    
                    // Resetar avaliação
                    stars.forEach(star => {
                        star.classList.remove('active');
                        star.style.color = '#ddd';
                    });
                    selectedRating = 0;
                    submitBtn.disabled = true;
                }
            });
        }

        // Inicializar botões de contato
        function initializeContactButtons() {
            document.querySelectorAll('.contact-btn').forEach(btn => {
                btn.addEventListener('click', function() {
                    const action = this.dataset.action;
                    
                    switch(action) {
                        case 'call':
                            // Simular ligação (em app real, usaria tel:)
                            showToast('Abrindo discador...', 'info');
                            break;
                            
                        case 'email':
                            // Simular email (em app real, usaria mailto:)
                            showToast('Abrindo cliente de e-mail...', 'info');
                            break;
                            
                        case 'whatsapp':
                            // Simular WhatsApp (em app real, usaria API do WhatsApp)
                            showToast('Abrindo WhatsApp...', 'info');
                            break;
                    }
                });
            });
        }

        // Debounce para busca
        function debounce(func, wait) {
            let timeout;
            return function executedFunction(...args) {
                const later = () => {
                    clearTimeout(timeout);
                    func(...args);
                };
                clearTimeout(timeout);
                timeout = setTimeout(later, wait);
            };
        }

        // Alternar modo escuro
        function toggleDarkMode() {
            isDarkMode = !isDarkMode;
            document.body.classList.toggle('dark-mode');
            
            const icon = document.getElementById('dark-mode-toggle');
            if (isDarkMode) {
                icon.innerHTML = '<i class="fas fa-sun"></i>';
                icon.setAttribute('aria-label', 'Alternar para modo claro');
            } else {
                icon.innerHTML = '<i class="fas fa-moon"></i>';
                icon.setAttribute('aria-label', 'Alternar para modo escuro');
            }
            
            localStorage.setItem('darkMode', isDarkMode);
            showToast(`Modo ${isDarkMode ? 'escuro' : 'claro'} ativado`, 'info');
        }

        // Carregar tela de perfil
        function loadProfileScreen() {
            if (!currentUser) return;
            
            // Atualizar informações do perfil
            document.getElementById('profile-name').textContent = currentUser.name;
            document.getElementById('profile-matricula').textContent = `Matrícula: ${currentUser.matricula}`;
            document.getElementById('profile-turma').textContent = `Turma: ${currentUser.turma}`;
            
            // Atualizar avatar
            updateProfileAvatar();
            
            // Calcular estatísticas
            const orders = JSON.parse(localStorage.getItem('sesiOrders')) || [];
            const userOrders = orders.filter(order => 
                order.studentMatricula === currentUser.matricula
            );
            
            // Total de pedidos
            document.getElementById('total-orders').textContent = userOrders.length;
            
            // Total gasto
            const totalSpent = userOrders.reduce((sum, order) => sum + order.total, 0);
            document.getElementById('total-spent').textContent = `R$ ${totalSpent.toFixed(2)}`;
            
            // Categoria favorita
            const categoryCount = {};
            userOrders.forEach(order => {
                order.items.forEach(item => {
                    if (categoryCount[item.category]) {
                        categoryCount[item.category]++;
                    } else {
                        categoryCount[item.category] = 1;
                    }
                });
            });
            
            let favoriteCategory = '-';
            let maxCount = 0;
            
            for (const category in categoryCount) {
                if (categoryCount[category] > maxCount) {
                    maxCount = categoryCount[category];
                    favoriteCategory = category;
                }
            }
            
            // Traduzir categoria
            const categoryTranslations = {
                'lanches': 'Lanches',
                'bebidas': 'Bebidas',
                'sobremesas': 'Sobremesas'
            };
            
            document.getElementById('favorite-category').textContent = 
                categoryTranslations[favoriteCategory] || favoriteCategory;
        }

        // Atualizar avatar no perfil
        function updateProfileAvatar() {
            const profileAvatar = document.getElementById('profile-avatar');
            
            if (currentUser.avatar) {
                profileAvatar.innerHTML = `<img src="${currentUser.avatar}" alt="Avatar de ${currentUser.name}">`;
            } else {
                profileAvatar.innerHTML = '<i class="fas fa-user"></i>';
            }
        }

        // Carregar tela de editar perfil
        function loadEditProfileScreen() {
            if (!currentUser) return;
            
            // Preencher campos com dados atuais
            document.getElementById('edit-name').value = currentUser.name || '';
            document.getElementById('edit-matricula').value = currentUser.matricula || '';
            document.getElementById('edit-turma').value = currentUser.turma || '';
            document.getElementById('edit-email').value = currentUser.email || '';
            document.getElementById('edit-phone').value = currentUser.phone || '';
            
            // Limpar campos de senha
            document.getElementById('current-password').value = '';
            document.getElementById('new-password').value = '';
            document.getElementById('confirm-new-password').value = '';
            
            // Atualizar avatar preview
            updateAvatarPreview();
        }

        // Atualizar preview do avatar
        function updateAvatarPreview() {
            const avatarPreview = document.getElementById('avatar-preview');
            
            if (currentUser.avatar) {
                avatarPreview.innerHTML = `<img src="${currentUser.avatar}" alt="Preview do avatar">`;
            } else {
                avatarPreview.innerHTML = '<i class="fas fa-user"></i>';
            }
        }

        // Upload de avatar
        function handleAvatarUpload(event) {
            const file = event.target.files[0];
            if (!file) return;
            
            if (!file.type.startsWith('image/')) {
                showToast('Por favor, selecione uma imagem válida', 'error');
                return;
            }
            
            if (file.size > 5 * 1024 * 1024) { // 5MB
                showToast('A imagem deve ter no máximo 5MB', 'error');
                return;
            }
            
            const reader = new FileReader();
            reader.onload = function(e) {
                // Salvar avatar no usuário atual
                currentUser.avatar = e.target.result;
                
                // Atualizar preview
                updateAvatarPreview();
                
                // Salvar no localStorage imediatamente
                saveUserAvatar();
                
                showToast('Foto atualizada com sucesso!', 'success');
            };
            reader.readAsDataURL(file);
        }

        // Salvar avatar do usuário no localStorage
        function saveUserAvatar() {
            // Atualizar usuário atual
            localStorage.setItem('currentUser', JSON.stringify(currentUser));
            
            // Atualizar na lista de usuários
            const userIndex = users.findIndex(u => u.matricula === currentUser.matricula);
            if (userIndex !== -1) {
                users[userIndex] = {...currentUser};
                localStorage.setItem('sesiUsers', JSON.stringify(users));
            }
            
            // Atualizar avatar no perfil
            updateProfileAvatar();
        }

        // Salvar alterações do perfil
        function saveProfileChanges() {
            const name = document.getElementById('edit-name').value.trim();
            const turma = document.getElementById('edit-turma').value.trim();
            const email = document.getElementById('edit-email').value.trim();
            const phone = document.getElementById('edit-phone').value.trim();
            
            const currentPassword = document.getElementById('current-password').value;
            const newPassword = document.getElementById('new-password').value;
            const confirmNewPassword = document.getElementById('confirm-new-password').value;
            
            // Validações básicas
            if (!name) {
                showToast('O nome é obrigatório', 'error');
                return;
            }
            
            if (!turma) {
                showToast('A turma é obrigatória', 'error');
                return;
            }
            
            // Verificar se está tentando alterar senha
            if (currentPassword || newPassword || confirmNewPassword) {
                if (!currentPassword) {
                    showToast('Digite sua senha atual para alterar a senha', 'error');
                    return;
                }
                
                if (currentPassword !== currentUser.password) {
                    showToast('Senha atual incorreta', 'error');
                    return;
                }
                
                if (!newPassword) {
                    showToast('Digite a nova senha', 'error');
                    return;
                }
                
                if (newPassword.length < 4) {
                    showToast('A nova senha deve ter pelo menos 4 caracteres', 'error');
                    return;
                }
                
                if (newPassword !== confirmNewPassword) {
                    showToast('As senhas não coincidem', 'error');
                    return;
                }
                
                // Atualizar senha
                currentUser.password = newPassword;
            }
            
            // Atualizar dados do usuário
            currentUser.name = name;
            currentUser.turma = turma;
            currentUser.email = email;
            currentUser.phone = phone;
            
            // Salvar no localStorage
            localStorage.setItem('currentUser', JSON.stringify(currentUser));
            
            // Atualizar lista de usuários
            const userIndex = users.findIndex(u => u.matricula === currentUser.matricula);
            if (userIndex !== -1) {
                users[userIndex] = {...currentUser};
                localStorage.setItem('sesiUsers', JSON.stringify(users));
            }
            
            // Atualizar header
            document.getElementById('user-name').textContent = currentUser.name;
            
            showToast('Perfil atualizado com sucesso!', 'success');
            
            // Voltar para a tela de perfil
            setTimeout(() => {
                loadProfileScreen();
                showScreen('profile', 'right');
            }, 1500);
        }

        // Carregar tela de favoritos
        function loadFavoritesScreen() {
            const favoritesContainer = document.getElementById('favorites-items');
            favoritesContainer.innerHTML = '';
            
            if (favorites.length === 0) {
                favoritesContainer.innerHTML = `
                    <div class="empty-state" style="grid-column: 1 / -1;">
                        <i class="fas fa-heart"></i>
                        <h3>Nenhum item favorito</h3>
                        <p>Adicione itens aos favoritos clicando no coração</p>
                    </div>
                `;
                return;
            }
            
            favorites.forEach(itemId => {
                const item = menuItems.find(i => i.id === itemId);
                if (item) {
                    const itemElement = document.createElement('div');
                    itemElement.className = 'menu-item';
                    itemElement.innerHTML = `
                        <div class="item-image">
                            <img src="${item.image}" alt="${item.name}" loading="lazy" onerror="this.src='https://via.placeholder.com/300x180?text=Imagem+Indisponível'">
                        </div>
                        <div class="item-details">
                            <div class="item-name">${item.name}</div>
                            <div class="item-description">${item.description}</div>
                            <div class="item-ingredients">${item.ingredients}</div>
                            <div class="item-info">
                                <div class="item-price">R$ ${item.price.toFixed(2)}</div>
                                <div class="item-time">
                                    <i class="fas fa-clock"></i> ${item.time}
                                </div>
                            </div>
                            <div class="item-actions">
                                <button class="add-to-cart" data-id="${item.id}" aria-label="Adicionar ${item.name} ao carrinho">
                                    Adicionar
                                </button>
                                <button class="favorite-btn active" data-id="${item.id}" aria-label="Remover ${item.name} dos favoritos">
                                    <i class="fas fa-heart"></i>
                                </button>
                            </div>
                        </div>
                    `;
                    favoritesContainer.appendChild(itemElement);
                }
            });
            
            // Adicionar eventos aos botões
            document.querySelectorAll('#favorites-items .add-to-cart').forEach(btn => {
                btn.addEventListener('click', function() {
                    const itemId = parseInt(this.dataset.id);
                    addToCart(itemId);
                });
            });
            
            document.querySelectorAll('#favorites-items .favorite-btn').forEach(btn => {
                btn.addEventListener('click', function() {
                    const itemId = parseInt(this.dataset.id);
                    toggleFavorite(itemId);
                });
            });
        }

        // Carregar tela de notificações
        function loadNotificationsScreen() {
            const notificationsContainer = document.getElementById('notifications-list');
            notificationsContainer.innerHTML = '';
            
            if (notifications.length === 0) {
                notificationsContainer.innerHTML = `
                    <div class="empty-state">
                        <i class="fas fa-bell"></i>
                        <h3>Nenhuma notificação</h3>
                        <p>Você não tem notificações no momento</p>
                    </div>
                `;
                return;
            }
            
            // Ordenar notificações por data (mais recentes primeiro)
            const sortedNotifications = [...notifications].sort((a, b) => 
                new Date(b.time) - new Date(a.time)
            );
            
            sortedNotifications.forEach(notification => {
                const notificationElement = document.createElement('div');
                notificationElement.className = `notification-item ${notification.read ? '' : 'unread'}`;
                
                const notificationDate = new Date(notification.time);
                const formattedDate = notificationDate.toLocaleDateString('pt-BR');
                const formattedTime = notificationDate.toLocaleTimeString('pt-BR', { hour: '2-digit', minute: '2-digit' });
                
                notificationElement.innerHTML = `
                    <div class="notification-header">
                        <div class="notification-title">${notification.title}</div>
                        <div class="notification-time">${formattedDate} às ${formattedTime}</div>
                    </div>
                    <div class="notification-content">
                        ${notification.content}
                    </div>
                `;
                
                notificationElement.addEventListener('click', function() {
                    if (!notification.read) {
                        notification.read = true;
                        localStorage.setItem('sesiNotifications', JSON.stringify(notifications));
                        this.classList.remove('unread');
                        updateNotificationBadge();
                    }
                });
                
                notificationsContainer.appendChild(notificationElement);
            });
        }

        // Atualizar badge de notificações
        function updateNotificationBadge() {
            const unreadCount = notifications.filter(n => !n.read).length;
            const badge = document.getElementById('notification-badge');
            
            if (unreadCount > 0) {
                badge.textContent = unreadCount;
                badge.style.display = 'flex';
            } else {
                badge.style.display = 'none';
            }
        }

        // Alternar favorito
        function toggleFavorite(itemId) {
            const index = favorites.indexOf(itemId);
            
            if (index === -1) {
                // Adicionar aos favoritos
                favorites.push(itemId);
                showToast('Item adicionado aos favoritos!', 'success');
            } else {
                // Remover dos favoritos
                favorites.splice(index, 1);
                showToast('Item removido dos favoritos', 'info');
            }
            
            localStorage.setItem('sesiFavorites', JSON.stringify(favorites));
            
            // Atualizar a tela atual se necessário
            if (currentScreen === 'favorites') {
                loadFavoritesScreen();
            } else if (currentScreen === 'main') {
                loadMenuItems();
            }
        }

        // Função de cadastro
        function handleRegister() {
            const name = document.getElementById('reg-name').value.trim();
            const matricula = document.getElementById('reg-matricula').value.trim();
            const turma = document.getElementById('reg-turma').value.trim();
            const password = document.getElementById('reg-password').value;
            const confirmPassword = document.getElementById('reg-confirm-password').value;
            
            if (!name || !matricula || !turma || !password || !confirmPassword) {
                showToast('Por favor, preencha todos os campos', 'error');
                return;
            }
            
            if (password.length < 4) {
                showToast('A senha deve ter pelo menos 4 caracteres', 'error');
                return;
            }
            
            if (password !== confirmPassword) {
                showToast('As senhas não coincidem', 'error');
                return;
            }
            
            if (users.find(user => user.matricula === matricula)) {
                showToast('Esta matrícula já está cadastrada', 'error');
                return;
            }
            
            const newUser = {
                id: Date.now(),
                name: name,
                matricula: matricula,
                turma: turma,
                password: password
            };
            
            users.push(newUser);
            localStorage.setItem('sesiUsers', JSON.stringify(users));
            
            showToast('Cadastro realizado com sucesso!', 'success');
            setTimeout(() => {
                showScreen('login');
            }, 1500);
            
            document.getElementById('reg-name').value = '';
            document.getElementById('reg-matricula').value = '';
            document.getElementById('reg-turma').value = '';
            document.getElementById('reg-password').value = '';
            document.getElementById('reg-confirm-password').value = '';
        }

        // Função de login
        function handleLogin() {
            const matricula = document.getElementById('matricula').value.trim();
            const password = document.getElementById('password').value;
            
            if (!matricula || !password) {
                showToast('Por favor, preencha todos os campos', 'error');
                return;
            }
            
            const user = users.find(u => u.matricula === matricula && u.password === password);
            
            if (!user) {
                showToast('Matrícula ou senha incorretos', 'error');
                return;
            }
            
            currentUser = user;
            localStorage.setItem('currentUser', JSON.stringify(currentUser));
            
            document.getElementById('user-name').textContent = currentUser.name;
            showScreen('main');
            loadMenuItems();
            updateNotificationBadge();
            
            document.getElementById('matricula').value = '';
            document.getElementById('password').value = '';
            
            showToast(`Bem-vindo, ${currentUser.name}!`, 'success');
        }

        // Função de logout
        function handleLogout() {
            if (confirm(`Deseja sair da conta de ${currentUser.name}?`)) {
                currentUser = null;
                localStorage.removeItem('currentUser');
                cart = [];
                localStorage.removeItem('sesiCart');
                updateCartCount();
                showScreen('welcome');
                showToast('Você saiu da sua conta', 'info');
            }
        }

        // Carregar itens do menu
        function loadMenuItems(category = 'all') {
            const menuContainer = document.getElementById('menu-items');
            menuContainer.innerHTML = '';
            
            const searchTerm = document.getElementById('search-input').value.toLowerCase();
            const priceFilter = document.getElementById('price-filter').value;
            
            let filteredItems = category === 'all' 
                ? menuItems 
                : menuItems.filter(item => item.category === category);
            
            if (searchTerm) {
                filteredItems = filteredItems.filter(item => 
                    item.name.toLowerCase().includes(searchTerm) || 
                    item.description.toLowerCase().includes(searchTerm) ||
                    item.ingredients.toLowerCase().includes(searchTerm)
                );
            }
            
            if (priceFilter !== 'all') {
                filteredItems = filteredItems.filter(item => {
                    const price = item.price;
                    switch(priceFilter) {
                        case '0-10': return price <= 10;
                        case '10-20': return price > 10 && price <= 20;
                        case '20-30': return price > 20 && price <= 30;
                        case '30+': return price > 30;
                        default: return true;
                    }
                });
            }
            
            if (filteredItems.length === 0) {
                menuContainer.innerHTML = `
                    <div class="empty-state" style="grid-column: 1 / -1;">
                        <i class="fas fa-search"></i>
                        <h3>Nenhum item encontrado</h3>
                        <p>Tente ajustar os filtros ou a busca</p>
                    </div>
                `;
                return;
            }
            
            filteredItems.forEach(item => {
                const isFavorite = favorites.includes(item.id);
                const itemElement = document.createElement('div');
                itemElement.className = 'menu-item';
                itemElement.innerHTML = `
                    <div class="item-image">
                        <img src="${item.image}" alt="${item.name}" loading="lazy" onerror="this.src='https://via.placeholder.com/300x180?text=Imagem+Indisponível'">
                    </div>
                    <div class="item-details">
                        <div class="item-name">${item.name}</div>
                        <div class="item-description">${item.description}</div>
                        <div class="item-ingredients">${item.ingredients}</div>
                        <div class="item-info">
                            <div class="item-price">R$ ${item.price.toFixed(2)}</div>
                            <div class="item-time">
                                <i class="fas fa-clock"></i> ${item.time}
                            </div>
                        </div>
                        <div class="item-actions">
                            <button class="add-to-cart" data-id="${item.id}" aria-label="Adicionar ${item.name} ao carrinho">
                                Adicionar
                            </button>
                            <button class="favorite-btn ${isFavorite ? 'active' : ''}" data-id="${item.id}" aria-label="${isFavorite ? 'Remover' : 'Adicionar'} ${item.name} ${isFavorite ? 'dos' : 'aos'} favoritos">
                                <i class="fas fa-heart"></i>
                            </button>
                        </div>
                    </div>
                `;
                menuContainer.appendChild(itemElement);
            });
            
            document.querySelectorAll('.add-to-cart').forEach(btn => {
                btn.addEventListener('click', function() {
                    const itemId = parseInt(this.dataset.id);
                    addToCart(itemId);
                });
            });
            
            document.querySelectorAll('.favorite-btn').forEach(btn => {
                btn.addEventListener('click', function() {
                    const itemId = parseInt(this.dataset.id);
                    toggleFavorite(itemId);
                });
            });
        }

        // Filtrar itens do menu
        function filterMenuItems() {
            const activeCategory = document.querySelector('.category-btn.active').dataset.category;
            loadMenuItems(activeCategory);
        }

        // Adicionar item ao carrinho
        function addToCart(itemId) {
            const item = menuItems.find(i => i.id === itemId);
            const existingItem = cart.find(i => i.id === itemId);
            
            if (existingItem) {
                existingItem.quantity += 1;
            } else {
                cart.push({
                    ...item,
                    quantity: 1
                });
            }
            
            localStorage.setItem('sesiCart', JSON.stringify(cart));
            updateCartCount();
            updateCartTotal();
            
            const button = document.querySelector(`.add-to-cart[data-id="${itemId}"]`);
            const originalText = button.textContent;
            button.textContent = '✓ Adicionado!';
            button.disabled = true;
            button.style.backgroundColor = '#4CAF50';
            
            setTimeout(() => {
                button.textContent = originalText;
                button.disabled = false;
                button.style.backgroundColor = '';
            }, 1500);
            
            showToast(`${item.name} adicionado ao carrinho!`, 'success');
        }

        // Atualizar total do carrinho
        function updateCartTotal() {
            const total = cart.reduce((sum, item) => sum + (item.price * item.quantity), 0);
            document.getElementById('cart-total-value').textContent = total.toFixed(2);
        }

        // Atualizar contador do carrinho
        function updateCartCount() {
            const totalItems = cart.reduce((sum, item) => sum + item.quantity, 0);
            document.getElementById('cart-count').textContent = totalItems;
            document.getElementById('nav-cart-count').textContent = totalItems;
            
            if (totalItems > 0) {
                document.getElementById('nav-cart-count').style.display = 'flex';
            } else {
                document.getElementById('nav-cart-count').style.display = 'none';
            }
            
            if (screens.cart.classList.contains('active')) {
                updateCartScreen();
            }
        }

        // Atualizar tela do carrinho
        function updateCartScreen() {
            const cartContainer = document.getElementById('cart-items');
            const totalValue = document.getElementById('cart-total-value');
            
            cartContainer.innerHTML = '';
            
            if (cart.length === 0) {
                cartContainer.innerHTML = `
                    <div class="empty-state">
                        <i class="fas fa-shopping-cart"></i>
                        <h3>Seu carrinho está vazio</h3>
                        <p>Adicione alguns itens deliciosos!</p>
                    </div>
                `;
                totalValue.textContent = '0,00';
                document.getElementById('empty-cart-btn').style.display = 'none';
                document.getElementById('checkout-btn').disabled = true;
                return;
            }
            
            let total = 0;
            
            document.getElementById('empty-cart-btn').style.display = 'block';
            document.getElementById('checkout-btn').disabled = false;
            
            cart.forEach(item => {
                const itemTotal = item.price * item.quantity;
                total += itemTotal;
                
                const itemElement = document.createElement('div');
                itemElement.className = 'cart-item';
                itemElement.innerHTML = `
                    <div class="cart-item-details">
                        <div class="cart-item-name">${item.name}</div>
                        <div class="cart-item-price">R$ ${item.price.toFixed(2)}</div>
                    </div>
                    <div class="cart-item-actions">
                        <div class="cart-item-quantity">
                            <button class="quantity-btn decrease-btn" data-id="${item.id}" aria-label="Diminuir quantidade">
                                -
                            </button>
                            <span aria-live="polite">${item.quantity}</span>
                            <button class="quantity-btn increase-btn" data-id="${item.id}" aria-label="Aumentar quantidade">
                                +
                            </button>
                        </div>
                        <div class="cart-item-total">
                            R$ ${itemTotal.toFixed(2)}
                        </div>
                        <button class="remove-btn" data-id="${item.id}" title="Remover item" aria-label="Remover ${item.name} do carrinho">
                            <i class="fas fa-trash"></i>
                        </button>
                    </div>
                `;
                cartContainer.appendChild(itemElement);
            });
            
            totalValue.textContent = total.toFixed(2);
            
            document.querySelectorAll('.decrease-btn').forEach(btn => {
                btn.addEventListener('click', function() {
                    const itemId = parseInt(this.dataset.id);
                    decreaseQuantity(itemId);
                });
            });
            
            document.querySelectorAll('.increase-btn').forEach(btn => {
                btn.addEventListener('click', function() {
                    const itemId = parseInt(this.dataset.id);
                    increaseQuantity(itemId);
                });
            });
            
            document.querySelectorAll('.remove-btn').forEach(btn => {
                btn.addEventListener('click', function() {
                    const itemId = parseInt(this.dataset.id);
                    removeFromCart(itemId);
                });
            });
        }

        // Diminuir quantidade
        function decreaseQuantity(itemId) {
            const item = cart.find(i => i.id === itemId);
            if (item) {
                if (item.quantity > 1) {
                    item.quantity -= 1;
                } else {
                    cart = cart.filter(i => i.id !== itemId);
                }
                localStorage.setItem('sesiCart', JSON.stringify(cart));
                updateCartCount();
                updateCartTotal();
                showToast('Quantidade atualizada!', 'success');
            }
        }

        // Aumentar quantidade
        function increaseQuantity(itemId) {
            const item = cart.find(i => i.id === itemId);
            if (item) {
                item.quantity += 1;
                localStorage.setItem('sesiCart', JSON.stringify(cart));
                updateCartCount();
                updateCartTotal();
                showToast('Quantidade atualizada!', 'success');
            }
        }

        // Remover item do carrinho
        function removeFromCart(itemId) {
            const item = cart.find(i => i.id === itemId);
            if (confirm(`Remover ${item.name} do carrinho?`)) {
                cart = cart.filter(item => item.id !== itemId);
                localStorage.setItem('sesiCart', JSON.stringify(cart));
                updateCartCount();
                updateCartTotal();
                showToast(`${item.name} removido do carrinho!`, 'success');
            }
        }

        // Esvaziar carrinho
        function emptyCart() {
            if (cart.length === 0) {
                showToast('O carrinho já está vazio!', 'info');
                return;
            }
            
            if (confirm('Tem certeza que deseja esvaziar todo o carrinho?')) {
                cart = [];
                localStorage.removeItem('sesiCart');
                updateCartCount();
                updateCartTotal();
                showToast('Carrinho esvaziado!', 'success');
            }
        }

        // Processar checkout
        function handleCheckout() {
            if (cart.length === 0) {
                showToast('Adicione itens ao carrinho antes de finalizar', 'error');
                return;
            }
            
            updatePaymentScreen();
            showScreen('payment', 'left');
        }

        // Mostrar toast notification
        function showToast(message, type = 'info') {
            const existingToast = document.querySelector('.toast');
            if (existingToast) {
                existingToast.remove();
            }
            
            const toast = document.createElement('div');
            toast.className = `toast ${type}`;
            toast.textContent = message;
            toast.setAttribute('aria-live', 'polite');
            
            document.body.appendChild(toast);
            
            setTimeout(() => {
                if (toast.parentNode) {
                    toast.parentNode.removeChild(toast);
                }
            }, 3000);
        }

        // Atualizar tela de pagamento
        function updatePaymentScreen() {
            const orderSummary = document.getElementById('order-summary');
            const orderTotal = document.getElementById('order-total');
            const pixValue = document.getElementById('pix-value');
            
            orderSummary.innerHTML = '';
            
            if (cart.length === 0) {
                orderSummary.innerHTML = '<p style="text-align: center; padding: 20px;">Nenhum item no pedido</p>';
                orderTotal.textContent = '0,00';
                pixValue.textContent = '0,00';
                return;
            }
            
            let total = 0;
            
            cart.forEach(item => {
                const itemTotal = item.price * item.quantity;
                total += itemTotal;
                
                const itemElement = document.createElement('div');
                itemElement.className = 'confirmation-item';
                itemElement.style.marginBottom = '8px';
                itemElement.innerHTML = `
                    <span>${item.quantity}x ${item.name}</span>
                    <span>R$ ${itemTotal.toFixed(2)}</span>
                `;
                orderSummary.appendChild(itemElement);
            });
            
            orderTotal.textContent = total.toFixed(2);
            pixValue.textContent = total.toFixed(2);
        }

        // Gerar QR Code do PIX
        function generatePixQRCode() {
            const qrCodeContainer = document.getElementById('pix-qr-code');
            const total = cart.reduce((sum, item) => sum + (item.price * item.quantity), 0);
            
            document.getElementById('pix-value').textContent = total.toFixed(2);
            
            qrCodeContainer.innerHTML = '';
            
            const canvas = document.createElement('canvas');
            canvas.width = 200;
            canvas.height = 200;
            const ctx = canvas.getContext('2d');
            
            ctx.fillStyle = 'white';
            ctx.fillRect(0, 0, 200, 200);
            
            ctx.fillStyle = 'black';
            for (let i = 0; i < 200; i += 8) {
                for (let j = 0; j < 200; j += 8) {
                    if (Math.random() > 0.5) {
                        ctx.fillRect(i, j, 6, 6);
                    }
                }
            }
            
            ctx.fillStyle = 'black';
            ctx.font = 'bold 18px Arial';
            ctx.textAlign = 'center';
            ctx.fillText('PIX', 100, 110);
            
            qrCodeContainer.appendChild(canvas);
        }

        // 🔥 CONFIRMAR PAGAMENTO COM FIREBASE
        async function confirmPayment() {
            if (!selectedPaymentMethod) {
                showToast('Por favor, selecione uma forma de pagamento', 'error');
                return;
            }
            
            const confirmBtn = document.getElementById('confirm-payment-btn');
            const originalText = confirmBtn.innerHTML;
            confirmBtn.innerHTML = '<div class="loading"></div> Processando...';
            confirmBtn.disabled = true;
            
            const total = cart.reduce((sum, item) => sum + (item.price * item.quantity), 0);
            const pedidoId = '#' + Math.floor(1000 + Math.random() * 9000);
            const qrCode = pedidoId + '_' + Math.random().toString(36).substr(2, 9);
            
            currentOrder = {
                id: pedidoId,
                items: [...cart],
                total: total,
                paymentMethod: selectedPaymentMethod,
                status: selectedPaymentMethod === 'pix' ? 'pago' : 'pendente',
                timestamp: new Date().toISOString(),
                studentName: currentUser.name,
                studentMatricula: currentUser.matricula,
                studentTurma: currentUser.turma,
                qrCode: qrCode,
                firebaseStatus: "confirmado"
            };
            
            try {
                if (db) {
                    await db.collection('pedidos').doc(pedidoId).set({
                        id: pedidoId,
                        cliente: currentUser.name,
                        itens: cart.map(item => ({
                            nome: item.name,
                            preco: item.price,
                            quantidade: item.quantity
                        })),
                        status: "confirmado",
                        pagamento: selectedPaymentMethod === 'pix' ? "pago" : "a_pagar_na_retirada",
                        observacoes: "",
                        data: new Date().toLocaleString('pt-BR'),
                        timestamp: firebase.firestore.FieldValue.serverTimestamp(),
                        qrCode: qrCode,
                        estudante: {
                            nome: currentUser.name,
                            matricula: currentUser.matricula,
                            turma: currentUser.turma
                        }
                    });
                    
                    console.log('✅ Pedido salvo no Firebase:', pedidoId);
                    document.getElementById('connectionStatus').className = 'connection-status connected';
                    document.getElementById('connectionStatus').textContent = '✅ Conectado';
                }
                
            } catch (error) {
                console.error('❌ Erro ao salvar no Firebase:', error);
                document.getElementById('connectionStatus').className = 'connection-status disconnected';
                document.getElementById('connectionStatus').textContent = '❌ Offline';
                showToast('Modo offline: pedido salvo localmente', 'info');
            }
            
            const orders = JSON.parse(localStorage.getItem('sesiOrders')) || [];
            orders.push(currentOrder);
            localStorage.setItem('sesiOrders', JSON.stringify(orders));
            
            // Adicionar notificação de pedido confirmado
            const newNotification = {
                id: Date.now(),
                title: "Pedido Confirmado!",
                content: `Seu pedido ${pedidoId} foi confirmado e está sendo preparado.`,
                time: new Date().toISOString(),
                read: false
            };
            notifications.unshift(newNotification);
            localStorage.setItem('sesiNotifications', JSON.stringify(notifications));
            updateNotificationBadge();
            
            cart = [];
            localStorage.removeItem('sesiCart');
            updateCartCount();
            
            updateConfirmationScreen();
            showScreen('confirmation', 'left');
            
            showToast('🎉 Pedido enviado para a cozinha!', 'success');
            
            setTimeout(() => {
                confirmBtn.innerHTML = originalText;
                confirmBtn.disabled = false;
            }, 2000);
        }

        // Atualizar tela de confirmação
        function updateConfirmationScreen() {
            const orderDetails = document.getElementById('order-details');
            const orderTotal = document.getElementById('order-total');
            const paymentStatus = document.getElementById('payment-status');
            const orderNumber = document.getElementById('order-number');
            
            orderDetails.innerHTML = '';
            
            currentOrder.items.forEach(item => {
                const itemElement = document.createElement('div');
                itemElement.className = 'confirmation-item';
                itemElement.innerHTML = `
                    <span>${item.quantity}x ${item.name}</span>
                    <span>R$ ${(item.price * item.quantity).toFixed(2)}</span>
                `;
                orderDetails.appendChild(itemElement);
            });
            
            orderTotal.textContent = currentOrder.total.toFixed(2);
            orderNumber.textContent = currentOrder.id;
            
            if (currentOrder.paymentMethod === 'pix') {
                paymentStatus.textContent = 'Pago';
                paymentStatus.style.color = 'green';
            } else {
                paymentStatus.textContent = 'A pagar na retirada';
                paymentStatus.style.color = 'orange';
            }
            
            generateOrderQRCode();
        }

        // Gerar QR Code do pedido
        function generateOrderQRCode() {
            const qrCodeContainer = document.getElementById('order-qr-code');
            
            qrCodeContainer.innerHTML = '';
            
            const canvas = document.createElement('canvas');
            canvas.width = 200;
            canvas.height = 200;
            const ctx = canvas.getContext('2d');
            
            ctx.fillStyle = 'white';
            ctx.fillRect(0, 0, 200, 200);
            
            ctx.fillStyle = 'black';
            for (let i = 0; i < 200; i += 6) {
                for (let j = 0; j < 200; j += 6) {
                    if (Math.random() > 0.5) {
                        ctx.fillRect(i, j, 4, 4);
                    }
                }
            }
            
            ctx.fillStyle = 'black';
            ctx.font = 'bold 16px Arial';
            ctx.textAlign = 'center';
            ctx.fillText(`Pedido ${currentOrder.id}`, 100, 110);
            
            qrCodeContainer.appendChild(canvas);
        }

        // Iniciar novo pedido
        function startNewOrder() {
            currentOrder = null;
            selectedPaymentMethod = null;
            showScreen('main', 'right');
        }

        // Carregar histórico de pedidos
        function loadOrderHistory() {
            const orderHistoryList = document.getElementById('order-history-list');
            orderHistoryList.innerHTML = '';
            
            const orders = JSON.parse(localStorage.getItem('sesiOrders')) || [];
            const userOrders = orders.filter(order => 
                order.studentMatricula === currentUser.matricula
            ).sort((a, b) => new Date(b.timestamp) - new Date(a.timestamp));
            
            if (userOrders.length === 0) {
                orderHistoryList.innerHTML = `
                    <div class="empty-state">
                        <i class="fas fa-history"></i>
                        <h3>Você ainda não fez nenhum pedido</h3>
                        <p>Faça seu primeiro pedido e ele aparecerá aqui!</p>
                    </div>
                `;
                return;
            }
            
            userOrders.forEach(order => {
                const orderCard = document.createElement('div');
                orderCard.className = 'order-card';
                
                const orderDate = new Date(order.timestamp);
                const formattedDate = orderDate.toLocaleDateString('pt-BR');
                const formattedTime = orderDate.toLocaleTimeString('pt-BR', { hour: '2-digit', minute: '2-digit' });
                
                orderCard.innerHTML = `
                    <div class="order-header">
                        <div>
                            <div class="order-number">Pedido ${order.id}</div>
                            <div class="order-date">${formattedDate} às ${formattedTime}</div>
                        </div>
                        <div class="order-status ${order.status === 'pago' ? 'status-pago' : 'status-pendente'}">
                            ${order.status === 'pago' ? 'Pago' : 'Pendente'}
                        </div>
                    </div>
                    <div class="order-items">
                        ${order.items.map(item => `
                            <div class="order-item">
                                <span>${item.quantity}x ${item.name}</span>
                                <span>R$ ${(item.price * item.quantity).toFixed(2)}</span>
                            </div>
                        `).join('')}
                    </div>
                    <div class="order-footer">
                        <div>
                            <strong>Forma de pagamento:</strong> 
                            ${order.paymentMethod === 'pix' ? 'PIX' : 
                              order.paymentMethod === 'dinheiro' ? 'Dinheiro' : 'Cartão'}
                        </div>
                        <div class="order-total">R$ ${order.total.toFixed(2)}</div>
                    </div>
                `;
                
                orderHistoryList.appendChild(orderCard);
            });
        }
    </script>
</body>
</html>
