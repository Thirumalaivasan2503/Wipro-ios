import SwiftUI

struct ContentView: View {
    @State private var display = "0"

    let buttons = [
        "7", "8", "9", "+",
        "4", "5", "6", "-",
        "1", "2", "3", "*",
        "C", "0", "=", "/"
    ]

    let columns = Array(
        repeating: GridItem(.flexible(), spacing: 10),
        count: 4
    )

    var body: some View {
        VStack(spacing: 20) {
            Text(display)
                .font(.largeTitle)
                .frame(maxWidth: .infinity, alignment: .trailing)
                .padding()

            LazyVGrid(columns: columns, spacing: 10) {
                ForEach(buttons, id: \.self) { button in
                    Button(button) {
                        if button == "C" {
                            display = "0"
                        } else {
                            display = button
                        }
                    }
                    .frame(height: 65)
                    .frame(maxWidth: .infinity)
                    .background(Color.blue.opacity(0.2))
                    .cornerRadius(12)
                }
            }
        }
        .padding()
    }
}
