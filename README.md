# valorant-app  import requests
import tkinter as tk
from tkinter import ttk
from PIL import Image, ImageTk
from io import BytesIO

URL = "https://valorant-api.com/v1/weapons?language=pt-BR"

# ======================
# DADOS
# ======================
def carregar_biblioteca():
    response = requests.get(URL)
    armas = response.json()["data"]
    biblioteca = []

    for arma in armas:
        for skin in arma["skins"]:
            if not skin["displayName"] or "Standard" in skin["displayName"]:
                continue

            finalizacao = any(level.get("streamedVideo") for level in skin["levels"])

            biblioteca.append({
                "arma": arma["displayName"],
                "skin": skin["displayName"],
                "imagem": skin["chromas"][0]["fullRender"],
                "finalizacao": finalizacao
            })

    biblioteca.sort(key=lambda x: x["skin"].lower())
    return biblioteca


# ======================
# APP
# ======================
class ValorantApp:
    def __init__(self, root):
        self.root = root
        self.root.title("Biblioteca de Skins do Valorant")
        self.root.geometry("900x600")

        self.biblioteca = carregar_biblioteca()
        self.imagem_atual = None

        self.criar_interface()
        self.atualizar_lista()

    def criar_interface(self):
        # Busca
        tk.Label(self.root, text="Buscar skin:").pack()
        self.busca = tk.Entry(self.root)
        self.busca.pack(fill="x", padx=10)
        self.busca.bind("<KeyRelease>", lambda e: self.atualizar_lista())

        # Filtros
        frame_filtros = tk.Frame(self.root)
        frame_filtros.pack(pady=5)

        tk.Label(frame_filtros, text="Arma:").grid(row=0, column=0)
        self.combo_arma = ttk.Combobox(frame_filtros, values=self.get_armas())
        self.combo_arma.set("Todas")
        self.combo_arma.grid(row=0, column=1)
        self.combo_arma.bind("<<ComboboxSelected>>", lambda e: self.atualizar_lista())

        self.var_finalizacao = tk.BooleanVar()
        tk.Checkbutton(
            frame_filtros,
            text="Somente com finalização",
            variable=self.var_finalizacao,
            command=self.atualizar_lista
        ).grid(row=0, column=2, padx=10)

        # Lista
        self.lista = tk.Listbox(self.root)
        self.lista.pack(side="left", fill="both", expand=True)
        self.lista.bind("<<ListboxSelect>>", self.mostrar_imagem)

        # Imagem
        self.label_imagem = tk.Label(self.root)
        self.label_imagem.pack(side="right", padx=10)

    def get_armas(self):
        armas = sorted(set(item["arma"] for item in self.biblioteca))
        return ["Todas"] + armas

    def atualizar_lista(self):
        self.lista.delete(0, tk.END)

        texto = self.busca.get().lower()
        arma = self.combo_arma.get()
        apenas_finalizacao = self.var_finalizacao.get()

        for item in self.biblioteca:
            if texto not in item["skin"].lower():
                continue
            if arma != "Todas" and item["arma"] != arma:
                continue
            if apenas_finalizacao and not item["finalizacao"]:
                continue

            self.lista.insert(tk.END, f"{item['skin']} ({item['arma']})")

    def mostrar_imagem(self, event):
        if not self.lista.curselection():
            return

        index = self.lista.curselection()[0]
        nome = self.lista.get(index).split(" (")[0]

        for item in self.biblioteca:
            if item["skin"] == nome:
                img_data = requests.get(item["imagem"]).content
                img = Image.open(BytesIO(img_data)).resize((350, 350))
                self.imagem_atual = ImageTk.PhotoImage(img)
                self.label_imagem.config(image=self.imagem_atual)
                break


# ======================
# EXECUÇÃO
# ======================
if __name__ == "__main__":
    root = tk.Tk()
    app = ValorantApp(root)
    root.mainloop()
