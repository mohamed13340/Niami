import SwiftUI

struct ContentView: View {
    @State private var messages: [String] = []
    @State private var newMessage: String = ""

    var body: some View {
        VStack(spacing: 0) {
            // Affichage des messages
            ScrollView {
                VStack(spacing: 4) {
                    ForEach(messages, id: \.self) { msg in
                        HStack {
                            Text(msg)
                                .padding()
                                .background(Color.white.opacity(0.2))
                                .cornerRadius(10)
                            Spacer()
                        }
                    }
                }
            }
            .background(Color.red.edgesIgnoringSafeArea(.all))

            // Zone d'écriture
            HStack {
                TextField("Écris ton message...", text: $newMessage)
                    .textFieldStyle(RoundedBorderTextFieldStyle())
                    .padding(.leading)

                Button(action: sendMessage) {
                    Text("Envoyer")
                        .foregroundColor(.white)
                        .padding()
                        .background(Color.black.opacity(0.7))
                        .cornerRadius(8)
                }
                .padding(.trailing)
            }
            .padding(.vertical, 5)
            .background(Color.red)
        }
    }

    func sendMessage() {
        guard !newMessage.isEmpty else { return }

        // Ajouter le message utilisateur
        messages.append("Moi: \(newMessage)")

        // Générer la réponse via le talker
        let response = talker(userInput: newMessage)
        messages.append("YAMI: \(response)")

        newMessage = ""
    }

    // Talker intégré : à remplacer par ton modèle Hugging Face ou logique réelle
    func talker(userInput: String) -> String {
        // Exemple simple
        return "Réponse automatique à '\(userInput)'"
    }
}

struct ContentView_Previews: PreviewProvider {
    static var previews: some View {
        ContentView()
    }
}
