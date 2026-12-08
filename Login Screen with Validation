import SwiftUI

struct ContentView: View {
    @State private var email = ""
    @State private var password = ""
    @State private var message = ""

    var body: some View {
        VStack(spacing: 20) {
            Image(systemName: "person.circle.fill")
                .font(.system(size: 70))
                .foregroundColor(.blue)

            Text("Welcome Back")
                .font(.largeTitle)
                .bold()

            TextField("Email Address", text: $email)
                .textFieldStyle(.roundedBorder)

            SecureField("Password", text: $password)
                .textFieldStyle(.roundedBorder)

            Button("Login") {
                if email.contains("@") && password.count >= 6 {
                    message = "Login Successful"
                } else {
                    message = "Enter valid details"
                }
            }
            .frame(maxWidth: .infinity)
            .padding()
            .background(Color.blue)
            .foregroundColor(.white)
            .cornerRadius(12)

            Text(message)
                .foregroundColor(.green)
        }
        .padding()
    }
}
