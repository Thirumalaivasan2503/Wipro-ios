import SwiftUI

struct Product: Identifiable {
    let id = UUID()
    let name: String
    let price: String
    let symbol: String
}

struct ContentView: View {
    let products = [
        Product(name: "Laptop", price: "₹45,000", symbol: "laptopcomputer"),
        Product(name: "Mobile", price: "₹20,000", symbol: "iphone"),
        Product(name: "Headphones", price: "₹2,000", symbol: "headphones"),
        Product(name: "Watch", price: "₹3,000", symbol: "applewatch")
    ]

    let columns = [
        GridItem(.flexible()),
        GridItem(.flexible())
    ]

    var body: some View {
        NavigationStack {
            ScrollView {
                LazyVGrid(columns: columns, spacing: 15) {
                    ForEach(products) { product in
                        VStack(spacing: 12) {
                            Image(systemName: product.symbol)
                                .font(.system(size: 40))
                                .foregroundColor(.blue)

                            Text(product.name)
                                .font(.headline)

                            Text(product.price)
                                .foregroundColor(.green)
                        }
                        .frame(maxWidth: .infinity)
                        .padding()
                        .background(Color.gray.opacity(0.1))
                        .cornerRadius(15)
                    }
                }
                .padding()
            }
            .navigationTitle("Products")
        }
    }
}
