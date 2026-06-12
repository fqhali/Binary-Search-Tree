# Dokumentasi Konsep, Implementasi, dan Penjelasan Binary Search Tree (BST)

Berikut adalah ringkasan materi mengenai Binary Search Tree (BST), kode program implementasi dalam bahasa C++ menggunakan *Inorder Traversal*, serta penjelasan mekanismenya yang disajikan murni dalam format **Markdown**.

---

## 📌 1. Konsep Singkat Binary Search Tree (BST)

**Binary Search Tree (BST)** adalah struktur data pohon biner berbasis simpul (*node*) yang memiliki sifat khusus untuk memudahkan pencarian data. Aturan utama susunan simpul pada BST adalah sebagai berikut:

* **Sub-pohon Kiri (*Left Subtree*):** Hanya berisi simpul-simpul dengan nilai yang **lebih kecil** daripada nilai simpul induk (*root*).
* **Sub-pohon Kanan (*Right Subtree*):** Hanya berisi simpul-simpul dengan nilai yang **lebih besar** daripada nilai simpul induk (*root*).
* **Sifat Rekursif:** Aturan di atas berlaku sama untuk setiap sub-pohon di dalamnya.



Karena struktur unik ini, proses pencarian, penyisipan (*insertion*), dan penghapusan (*deletion*) data dapat dilakukan dengan efisiensi rata-rata $O(\log n)$.

---

## 💻 2. Program BST dengan Inorder Traversal (C++)

Berikut adalah kode program lengkap C++ untuk membangun sebuah BST dan menampilkannya secara berurutan menggunakan metode *Inorder Traversal*.

```cpp
#include <iostream>
using namespace std;

// Struktur data untuk mendefinisikan satu simpul (Node) di dalam BST
struct Node {
    int data;
    Node* left;
    Node* right;

    // Konstruktor untuk membuat simpul baru
    Node(int value) {
        data = value;
        left = nullptr;
        right = nullptr;
    }
};

// Fungsi rekursif untuk menyisipkan (insert) data baru ke dalam BST
Node* insert(Node* root, int value) {
    // Jika pohon masih kosong, buat simpul baru sebagai root
    if (root == nullptr) {
        return new Node(value);
    }

    // Jika nilai baru lebih kecil, masukkan ke sub-pohon kiri
    if (value < root->data) {
        root->left = insert(root->left, value);
    }
    // Jika nilai baru lebih besar, masukkan ke sub-pohon kanan
    else if (value > root->data) {
        root->right = insert(root->right, value);
    }

    return root;
}

// Fungsi rekursif untuk melakukan penelusuran secara urut (Inorder Traversal)
void inorderTraversal(Node* root) {
    if (root == nullptr) {
        return;
    }

    // 1. Kunjungi sub-pohon kiri secara rekursif
    inorderTraversal(root->left);

    // 2. Cetak data pada simpul saat ini
    cout << root->data << " ";

    // 3. Kunjungi sub-pohon kanan secara rekursif
    inorderTraversal(root->right);
}

int main() {
    Node* root = nullptr;

    // Menyisipkan beberapa data ke dalam BST
    root = insert(root, 50);
    insert(root, 30);
    insert(root, 20);
    insert(root, 40);
    insert(root, 70);
    insert(root, 60);
    insert(root, 80);

    // Menampilkan hasil penelusuran
    cout << "=========================================" << endl;
    cout << "  PENELUSURAN BST (INORDER TRAVERSAL)   " << endl;
    cout << "=========================================" << endl;
    cout << "Hasil urutan data : ";
    inorderTraversal(root);
    cout << endl;
    cout << "=========================================" << endl;

    return 0;
}
```
Output:
```
=========================================
  PENELUSURAN BST (INORDER TRAVERSAL)   
=========================================
Hasil urutan data : 20 30 40 50 60 70 80 
================================
```
---

### 🔍 3. Gambaran Singkat Mekanisme Program

Logika operasional dari kode program C++ di atas didasarkan pada poin-poin berikut:

* **Representasi Objek (`struct Node`):** Setiap elemen di dalam pohon dimodelkan sebagai sebuah objek yang memiliki tiga komponen utama: variabel `data` untuk menampung nilai integer, serta dua penunjuk (*pointer*) bernama `left` dan `right` untuk merujuk ke cabang anak di bawahnya.
* **Logika Penyisipan (`insert`):** Fungsi ini bekerja secara rekursif. Ketika data baru dimasukkan (misalnya `30`), program akan membandingkannya dengan `root` (`50`). Karena $30 < 50$, program akan bergerak ke kiri. Jika posisi kiri masih kosong (`nullptr`), simpul baru akan ditempatkan di sana.
* **Prinsip Jalur Inorder (`inorderTraversal`):** Strategi penelusuran ini menggunakan pola langkah yang kaku dan berurutan secara rekursif, yaitu:
  $$\text{Kiri} \rightarrow \text{Root} \rightarrow \text{Kanan}$$
  Program dipaksa untuk terus menyelami cabang paling kiri hingga mentok, mencetak nilainya, kembali naik ke induk, lalu bergerak memeriksa cabang kanan.
* **Karakteristik Output:** Keunggulan utama dari kombinasi BST dan *Inorder Traversal* adalah **menghasilkan data yang otomatis terurut dari nilai terkecil hingga terbesar (*ascending*)**. Dari data acak yang dimasukkan pada fungsi `main` (`50, 30, 20, 40, 70, 60, 80`), program akan berhasil mencetak hasil akhir berupa urutan logis: 
  `20 30 40 50 60 70 80`
