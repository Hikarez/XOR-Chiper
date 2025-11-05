# Dokumentasi Aplikasi Manajemen Inventory

## 1. DESKRIPSI APLIKASI

### 1.1 Overview
Aplikasi Manajemen Inventory adalah sistem berbasis digital yang dirancang untuk mengelola stok barang, transaksi keluar-masuk barang, dan pelaporan inventory secara real-time. Aplikasi ini membantu perusahaan dalam mengoptimalkan pengelolaan persediaan barang dengan fitur-fitur yang komprehensif dan user-friendly.

### 1.2 Tujuan Aplikasi
- Mengelola data barang dan kategori produk
- Melacak stok barang secara real-time
- Mencatat transaksi masuk dan keluar barang
- Mengelola data supplier dan customer
- Menghasilkan laporan inventory yang akurat
- Memberikan notifikasi untuk stok minimum
- Mempermudah proses pengadaan barang

### 1.3 Fitur Utama

#### A. Manajemen Barang
- CRUD (Create, Read, Update, Delete) data barang
- Kategorisasi barang
- Tracking nomor SKU/barcode
- Foto produk
- Harga beli dan harga jual
- Stok minimum dan maksimum

#### B. Manajemen Transaksi
- Pencatatan barang masuk (purchase order)
- Pencatatan barang keluar (sales/distribution)
- Retur barang
- Transfer antar gudang
- History transaksi lengkap

#### C. Manajemen Supplier & Customer
- Database supplier
- Database customer
- Tracking pembelian per supplier
- Tracking penjualan per customer

#### D. Laporan & Analitik
- Laporan stok barang
- Laporan transaksi (harian, bulanan, tahunan)
- Laporan nilai inventory
- Laporan barang fast-moving dan slow-moving
- Laporan per kategori

#### E. Notifikasi & Alert
- Notifikasi stok minimum
- Alert barang expired (jika ada tanggal kadaluarsa)
- Notifikasi pending orders

#### F. Manajemen User
- Multi-level user (Admin, Manager, Staff)
- Role-based access control
- Activity log

### 1.4 Benefit
- Meningkatkan efisiensi operasional
- Mengurangi kesalahan pencatatan manual
- Mempercepat proses pengambilan keputusan
- Mencegah stock-out dan overstock
- Meningkatkan akurasi data inventory
- Menghemat biaya operasional

---

## 2. USE CASE DIAGRAM

### 2.1 Actor
1. **Admin** - Memiliki akses penuh ke semua fitur sistem
2. **Manager** - Mengelola inventory, melihat laporan, approve transaksi
3. **Staff Warehouse** - Input transaksi, update stok
4. **Staff Purchasing** - Mengelola purchase order dan supplier

### 2.2 Use Cases

```
┌─────────────────────────────────────────────────────────────────────┐
│                   INVENTORY MANAGEMENT SYSTEM                        │
│                                                                      │
│                                                                      │
│  Admin                                                               │
│  ┌─┐                                                                 │
│  │ │────────> Login                                                  │
│  └─┘            │                                                    │
│   │             │                                                    │
│   │             ├────> Manage User                                   │
│   │             │      - Create User                                 │
│   │             │      - Update User                                 │
│   │             │      - Delete User                                 │
│   │             │      - Assign Role                                 │
│   │             │                                                    │
│   │             ├────> View Activity Log                             │
│   │             │                                                    │
│   │             ├────> System Configuration                          │
│   │                                                                  │
│                                                                      │
│  Manager                                                             │
│  ┌─┐                                                                 │
│  │ │────────> Login                                                  │
│  └─┘            │                                                    │
│   │             │                                                    │
│   │             ├────> Manage Items                                  │
│   │             │      ├─> Create Item                               │
│   │             │      ├─> Update Item                               │
│   │             │      ├─> Delete Item                               │
│   │             │      ├─> View Item Details                         │
│   │             │      └─> Set Min/Max Stock                         │
│   │             │                                                    │
│   │             ├────> Manage Categories                             │
│   │             │      ├─> Create Category                           │
│   │             │      ├─> Update Category                           │
│   │             │      └─> Delete Category                           │
│   │             │                                                    │
│   │             ├────> View Reports                                  │
│   │             │      ├─> Stock Report                              │
│   │             │      ├─> Transaction Report                        │
│   │             │      ├─> Inventory Value Report                    │
│   │             │      ├─> Fast/Slow Moving Report                   │
│   │             │      └─> Export Report (PDF/Excel)                 │
│   │             │                                                    │
│   │             ├────> Approve Transactions                          │
│   │             │      ├─> Approve Purchase Order                    │
│   │             │      └─> Approve Stock Adjustment                  │
│   │             │                                                    │
│   │             └────> View Notifications                            │
│   │                    ├─> Low Stock Alert                           │
│   │                    └─> Expiry Alert                              │
│                                                                      │
│                                                                      │
│  Staff Warehouse                                                     │
│  ┌─┐                                                                 │
│  │ │────────> Login                                                  │
│  └─┘            │                                                    │
│   │             │                                                    │
│   │             ├────> Record Stock In                               │
│   │             │      ├─> Scan/Input Item                           │
│   │             │      ├─> Input Quantity                            │
│   │             │      ├─> Select Supplier                           │
│   │             │      └─> Save Transaction                          │
│   │             │                                                    │
│   │             ├────> Record Stock Out                              │
│   │             │      ├─> Scan/Input Item                           │
│   │             │      ├─> Input Quantity                            │
│   │             │      ├─> Select Customer                           │
│   │             │      └─> Save Transaction                          │
│   │             │                                                    │
│   │             ├────> Stock Transfer                                │
│   │             │      ├─> Select Source Warehouse                   │
│   │             │      ├─> Select Destination Warehouse              │
│   │             │      └─> Transfer Items                            │
│   │             │                                                    │
│   │             ├────> Stock Adjustment                              │
│   │             │      ├─> Physical Count                            │
│   │             │      └─> Adjust Stock                              │
│   │             │                                                    │
│   │             ├────> View Stock Level                              │
│   │             │                                                    │
│   │             └────> Search Item                                   │
│                                                                      │
│                                                                      │
│  Staff Purchasing                                                    │
│  ┌─┐                                                                 │
│  │ │────────> Login                                                  │
│  └─┘            │                                                    │
│   │             │                                                    │
│   │             ├────> Manage Suppliers                              │
│   │             │      ├─> Create Supplier                           │
│   │             │      ├─> Update Supplier                           │
│   │             │      ├─> Delete Supplier                           │
│   │             │      └─> View Supplier History                     │
│   │             │                                                    │
│   │             ├────> Create Purchase Order                         │
│   │             │      ├─> Select Supplier                           │
│   │             │      ├─> Add Items                                 │
│   │             │      ├─> Set Price & Quantity                      │
│   │             │      └─> Submit for Approval                       │
│   │             │                                                    │
│   │             ├────> Track Purchase Order                          │
│   │             │      ├─> View PO Status                            │
│   │             │      └─> Update PO Status                          │
│   │             │                                                    │
│   │             ├────> Manage Customers                              │
│   │             │      ├─> Create Customer                           │
│   │             │      ├─> Update Customer                           │
│   │             │      └─> View Customer History                     │
│   │             │                                                    │
│   │             └────> View Low Stock Items                          │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### 2.3 Use Case Descriptions

#### UC-01: Manage Items
- **Actor**: Manager
- **Precondition**: User sudah login
- **Main Flow**:
  1. Manager memilih menu Items
  2. System menampilkan daftar items
  3. Manager dapat create/update/delete item
  4. System menyimpan perubahan

#### UC-02: Record Stock In
- **Actor**: Staff Warehouse
- **Precondition**: User sudah login, Item sudah terdaftar
- **Main Flow**:
  1. Staff memilih menu Stock In
  2. Staff scan/input item
  3. Staff input quantity dan supplier
  4. System update stock
  5. System create transaction record

#### UC-03: View Reports
- **Actor**: Manager, Admin
- **Precondition**: User sudah login
- **Main Flow**:
  1. User memilih menu Reports
  2. User memilih jenis laporan
  3. User set parameter (date range, category, etc)
  4. System generate dan display report
  5. User dapat export report

---

## 3. CLASS DIAGRAM

### 3.1 Main Classes

```
┌─────────────────────────────────────────────────────────────────────┐
│                        CLASS DIAGRAM                                 │
│                                                                      │
│  ┌────────────────────┐                                             │
│  │      User          │                                             │
│  ├────────────────────┤                                             │
│  │ - userId: int      │                                             │
│  │ - username: string │                                             │
│  │ - password: string │                                             │
│  │ - email: string    │                                             │
│  │ - roleId: int      │                                             │
│  │ - isActive: bool   │                                             │
│  │ - createdAt: date  │                                             │
│  ├────────────────────┤                                             │
│  │ + login()          │                                             │
│  │ + logout()         │                                             │
│  │ + changePassword() │                                             │
│  │ + updateProfile()  │                                             │
│  └─────────┬──────────┘                                             │
│            │                                                         │
│            │ 1:1                                                     │
│            │                                                         │
│  ┌─────────▼──────────┐                                             │
│  │      Role          │                                             │
│  ├────────────────────┤                                             │
│  │ - roleId: int      │                                             │
│  │ - roleName: string │                                             │
│  │ - permissions: []  │                                             │
│  ├────────────────────┤                                             │
│  │ + getPermissions() │                                             │
│  │ + hasPermission()  │                                             │
│  └────────────────────┘                                             │
│                                                                      │
│                                                                      │
│  ┌────────────────────┐         ┌────────────────────┐             │
│  │     Category       │ 1     * │      Item          │             │
│  ├────────────────────┤◄────────┤────────────────────┤             │
│  │ - categoryId: int  │         │ - itemId: int      │             │
│  │ - name: string     │         │ - sku: string      │             │
│  │ - description: str │         │ - name: string     │             │
│  │ - parentId: int    │         │ - description: str │             │
│  │ - isActive: bool   │         │ - categoryId: int  │             │
│  ├────────────────────┤         │ - unitId: int      │             │
│  │ + create()         │         │ - buyPrice: decimal│             │
│  │ + update()         │         │ - sellPrice: decimal│            │
│  │ + delete()         │         │ - minStock: int    │             │
│  │ + getItems()       │         │ - maxStock: int    │             │
│  └────────────────────┘         │ - barcode: string  │             │
│                                 │ - imageUrl: string │             │
│                                 │ - isActive: bool   │             │
│                                 │ - createdAt: date  │             │
│                                 ├────────────────────┤             │
│                                 │ + create()         │             │
│                                 │ + update()         │             │
│                                 │ + delete()         │             │
│                                 │ + getStock()       │             │
│                                 │ + checkMinStock()  │             │
│                                 └─────────┬──────────┘             │
│                                           │                         │
│                                           │ 1:*                     │
│                                           │                         │
│  ┌────────────────────┐         ┌─────────▼──────────┐             │
│  │    Warehouse       │ 1     * │      Stock         │             │
│  ├────────────────────┤◄────────┤────────────────────┤             │
│  │ - warehouseId: int │         │ - stockId: int     │             │
│  │ - name: string     │         │ - itemId: int      │             │
│  │ - location: string │         │ - warehouseId: int │             │
│  │ - address: string  │         │ - quantity: int    │             │
│  │ - phone: string    │         │ - lastUpdate: date │             │
│  │ - isActive: bool   │         ├────────────────────┤             │
│  ├────────────────────┤         │ + addStock()       │             │
│  │ + create()         │         │ + reduceStock()    │             │
│  │ + update()         │         │ + getQuantity()    │             │
│  │ + getStocks()      │         │ + transferStock()  │             │
│  └────────────────────┘         └────────────────────┘             │
│                                                                      │
│                                                                      │
│  ┌────────────────────┐                                             │
│  │   Transaction      │                                             │
│  ├────────────────────┤                                             │
│  │ - transactionId: int│                                            │
│  │ - transactionNo: str│                                            │
│  │ - type: enum       │  (IN/OUT/TRANSFER/ADJUSTMENT)              │
│  │ - date: date       │                                             │
│  │ - warehouseId: int │                                             │
│  │ - supplierId: int  │                                             │
│  │ - customerId: int  │                                             │
│  │ - userId: int      │                                             │
│  │ - status: enum     │  (PENDING/APPROVED/COMPLETED)              │
│  │ - totalAmount: dec │                                             │
│  │ - notes: string    │                                             │
│  │ - createdAt: date  │                                             │
│  ├────────────────────┤                                             │
│  │ + create()         │                                             │
│  │ + approve()        │                                             │
│  │ + cancel()         │                                             │
│  │ + getDetails()     │                                             │
│  └─────────┬──────────┘                                             │
│            │ 1:*                                                    │
│            │                                                         │
│  ┌─────────▼──────────┐                                             │
│  │ TransactionDetail  │                                             │
│  ├────────────────────┤                                             │
│  │ - detailId: int    │                                             │
│  │ - transactionId: int│                                            │
│  │ - itemId: int      │                                             │
│  │ - quantity: int    │                                             │
│  │ - price: decimal   │                                             │
│  │ - subtotal: decimal│                                             │
│  │ - notes: string    │                                             │
│  ├────────────────────┤                                             │
│  │ + create()         │                                             │
│  │ + update()         │                                             │
│  │ + delete()         │                                             │
│  │ + calculateSubtotal()│                                           │
│  └────────────────────┘                                             │
│                                                                      │
│                                                                      │
│  ┌────────────────────┐                                             │
│  │     Supplier       │                                             │
│  ├────────────────────┤                                             │
│  │ - supplierId: int  │                                             │
│  │ - code: string     │                                             │
│  │ - name: string     │                                             │
│  │ - contact: string  │                                             │
│  │ - phone: string    │                                             │
│  │ - email: string    │                                             │
│  │ - address: string  │                                             │
│  │ - isActive: bool   │                                             │
│  ├────────────────────┤                                             │
│  │ + create()         │                                             │
│  │ + update()         │                                             │
│  │ + delete()         │                                             │
│  │ + getTransactions()│                                             │
│  └────────────────────┘                                             │
│                                                                      │
│                                                                      │
│  ┌────────────────────┐                                             │
│  │     Customer       │                                             │
│  ├────────────────────┤                                             │
│  │ - customerId: int  │                                             │
│  │ - code: string     │                                             │
│  │ - name: string     │                                             │
│  │ - contact: string  │                                             │
│  │ - phone: string    │                                             │
│  │ - email: string    │                                             │
│  │ - address: string  │                                             │
│  │ - isActive: bool   │                                             │
│  ├────────────────────┤                                             │
│  │ + create()         │                                             │
│  │ + update()         │                                             │
│  │ + delete()         │                                             │
│  │ + getTransactions()│                                             │
│  └────────────────────┘                                             │
│                                                                      │
│                                                                      │
│  ┌────────────────────┐                                             │
│  │   PurchaseOrder    │                                             │
│  ├────────────────────┤                                             │
│  │ - poId: int        │                                             │
│  │ - poNumber: string │                                             │
│  │ - supplierId: int  │                                             │
│  │ - orderDate: date  │                                             │
│  │ - expectedDate: date│                                            │
│  │ - receivedDate: date│                                            │
│  │ - status: enum     │  (DRAFT/PENDING/APPROVED/RECEIVED)         │
│  │ - totalAmount: dec │                                             │
│  │ - notes: string    │                                             │
│  │ - createdBy: int   │                                             │
│  │ - approvedBy: int  │                                             │
│  ├────────────────────┤                                             │
│  │ + create()         │                                             │
│  │ + submit()         │                                             │
│  │ + approve()        │                                             │
│  │ + receive()        │                                             │
│  │ + cancel()         │                                             │
│  └─────────┬──────────┘                                             │
│            │ 1:*                                                    │
│            │                                                         │
│  ┌─────────▼──────────┐                                             │
│  │ PurchaseOrderDetail│                                             │
│  ├────────────────────┤                                             │
│  │ - poDetailId: int  │                                             │
│  │ - poId: int        │                                             │
│  │ - itemId: int      │                                             │
│  │ - quantity: int    │                                             │
│  │ - receivedQty: int │                                             │
│  │ - price: decimal   │                                             │
│  │ - subtotal: decimal│                                             │
│  ├────────────────────┤                                             │
│  │ + create()         │                                             │
│  │ + update()         │                                             │
│  │ + receiveItems()   │                                             │
│  └────────────────────┘                                             │
│                                                                      │
│                                                                      │
│  ┌────────────────────┐                                             │
│  │    Notification    │                                             │
│  ├────────────────────┤                                             │
│  │ - notificationId: int│                                           │
│  │ - userId: int      │                                             │
│  │ - type: enum       │  (LOW_STOCK/EXPIRY/PO_APPROVAL)            │
│  │ - title: string    │                                             │
│  │ - message: string  │                                             │
│  │ - isRead: bool     │                                             │
│  │ - createdAt: date  │                                             │
│  ├────────────────────┤                                             │
│  │ + create()         │                                             │
│  │ + markAsRead()     │                                             │
│  │ + delete()         │                                             │
│  └────────────────────┘                                             │
│                                                                      │
│                                                                      │
│  ┌────────────────────┐                                             │
│  │     Report         │                                             │
│  ├────────────────────┤                                             │
│  │ - reportId: int    │                                             │
│  │ - type: enum       │                                             │
│  │ - parameters: json │                                             │
│  │ - generatedBy: int │                                             │
│  │ - generatedAt: date│                                             │
│  ├────────────────────┤                                             │
│  │ + generateStockReport()│                                         │
│  │ + generateTransactionReport()│                                   │
│  │ + generateValueReport()│                                         │
│  │ + exportToPDF()    │                                             │
│  │ + exportToExcel()  │                                             │
│  └────────────────────┘                                             │
│                                                                      │
│                                                                      │
│  ┌────────────────────┐                                             │
│  │   ActivityLog      │                                             │
│  ├────────────────────┤                                             │
│  │ - logId: int       │                                             │
│  │ - userId: int      │                                             │
│  │ - action: string   │                                             │
│  │ - module: string   │                                             │
│  │ - description: str │                                             │
│  │ - ipAddress: string│                                             │
│  │ - createdAt: date  │                                             │
│  ├────────────────────┤                                             │
│  │ + create()         │                                             │
│  │ + getByUser()      │                                             │
│  │ + getByModule()    │                                             │
│  └────────────────────┘                                             │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### 3.2 Class Relationships

1. **User - Role**: One-to-One
   - Setiap user memiliki satu role
   - Role menentukan permission user

2. **Category - Item**: One-to-Many
   - Satu category dapat memiliki banyak items
   - Setiap item termasuk dalam satu category

3. **Item - Stock**: One-to-Many
   - Satu item dapat ada di berbagai warehouse (multi-stock)
   - Setiap stock record terkait dengan satu item

4. **Warehouse - Stock**: One-to-Many
   - Satu warehouse menyimpan banyak stock records
   - Setiap stock record berada di satu warehouse

5. **Transaction - TransactionDetail**: One-to-Many
   - Satu transaction memiliki banyak detail items
   - Setiap detail terkait dengan satu transaction

6. **PurchaseOrder - PurchaseOrderDetail**: One-to-Many
   - Satu PO memiliki banyak items
   - Setiap detail terkait dengan satu PO

7. **Supplier - Transaction**: One-to-Many
   - Satu supplier dapat memiliki banyak transactions
   - Setiap transaction (type IN) terkait dengan satu supplier

8. **Customer - Transaction**: One-to-Many
   - Satu customer dapat memiliki banyak transactions
   - Setiap transaction (type OUT) terkait dengan satu customer

### 3.3 Enumerations

```
enum TransactionType {
    IN,           // Barang masuk
    OUT,          // Barang keluar
    TRANSFER,     // Transfer antar gudang
    ADJUSTMENT    // Penyesuaian stok
}

enum TransactionStatus {
    PENDING,      // Menunggu approval
    APPROVED,     // Sudah disetujui
    COMPLETED,    // Selesai
    CANCELLED     // Dibatalkan
}

enum POStatus {
    DRAFT,        // Draft PO
    PENDING,      // Menunggu approval
    APPROVED,     // Disetujui
    RECEIVED,     // Sudah diterima
    CANCELLED     // Dibatalkan
}

enum NotificationType {
    LOW_STOCK,         // Stok minimum
    EXPIRY_ALERT,      // Mendekati kadaluarsa
    PO_APPROVAL,       // PO perlu approval
    STOCK_ADJUSTMENT   // Ada penyesuaian stok
}

enum UserRole {
    ADMIN,
    MANAGER,
    STAFF_WAREHOUSE,
    STAFF_PURCHASING
}
```

---

## 4. DATABASE SCHEMA

### 4.1 ERD Structure

**Main Tables:**
1. users
2. roles
3. categories
4. items
5. warehouses
6. stocks
7. transactions
8. transaction_details
9. suppliers
10. customers
11. purchase_orders
12. purchase_order_details
13. notifications
14. activity_logs

### 4.2 Key Constraints
- Primary Keys: Setiap table memiliki auto-increment ID
- Foreign Keys: Enforce referential integrity
- Unique Constraints: username, email, SKU, barcode
- Check Constraints: quantity >= 0, price >= 0

---

## 5. TEKNOLOGI YANG DISARANKAN

### 5.1 Backend
- **Framework**: Node.js (Express) / Laravel / Django / Spring Boot
- **Database**: PostgreSQL / MySQL / MongoDB
- **Authentication**: JWT / OAuth2
- **API**: RESTful API / GraphQL

### 5.2 Frontend
- **Framework**: React / Vue.js / Angular
- **UI Library**: Material-UI / Ant Design / Bootstrap
- **State Management**: Redux / Vuex / Context API
- **Charting**: Chart.js / D3.js

### 5.3 Additional Tools
- **Barcode Scanner**: QuaggaJS / ZXing
- **Export**: jsPDF / ExcelJS
- **Notification**: Socket.io (real-time)
- **File Upload**: Multer / Firebase Storage

---

## 6. IMPLEMENTASI BEST PRACTICES

### 6.1 Security
- Password hashing (bcrypt)
- Input validation dan sanitization
- SQL injection prevention
- XSS protection
- CSRF tokens
- Rate limiting
- HTTPS/SSL

### 6.2 Performance
- Database indexing
- Caching (Redis)
- Pagination
- Lazy loading
- Image optimization
- API response compression

### 6.3 Code Quality
- Clean code principles
- Design patterns
- Code documentation
- Unit testing
- Integration testing
- Code review

### 6.4 Scalability
- Microservices architecture (optional)
- Load balancing
- Database replication
- CDN for static assets
- Message queue (RabbitMQ/Kafka)

---

## 7. ROADMAP PENGEMBANGAN

### Phase 1 - Core Features (2-3 bulan)
- User management & authentication
- Item & category management
- Basic stock in/out
- Simple reporting

### Phase 2 - Advanced Features (2-3 bulan)
- Purchase order system
- Multi-warehouse
- Advanced reporting
- Notifications

### Phase 3 - Optimization (1-2 bulan)
- Performance optimization
- Mobile responsive
- Barcode integration
- Export features

### Phase 4 - Enhancement (ongoing)
- Analytics dashboard
- Integration dengan sistem lain
- Mobile app
- AI forecasting

---

## KESIMPULAN

Aplikasi Manajemen Inventory ini dirancang dengan arsitektur yang scalable dan maintainable. Dengan fitur-fitur yang komprehensif, aplikasi ini dapat membantu perusahaan dalam mengelola inventory secara efisien dan akurat.

Dokumentasi ini dapat dijadikan acuan untuk development team dalam membangun sistem yang robust dan user-friendly.

---

**Generated Date**: 2025-11-05
**Version**: 1.0
