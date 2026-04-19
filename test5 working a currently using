from stegano import lsb
from tkinter import Tk, Label, Button, Text, filedialog, messagebox
import tkinter as tk


class SteganographyTool:
    def __init__(self, root):
        self.root = root
        self.root.title("Steganography Tool")

        self.cover_image_label = Label(root, text="Cover Image:")
        self.cover_image_label.pack()

        self.cover_image_text = Text(root, height=1, width=50)
        self.cover_image_text.pack()

        self.select_image_button = Button(root, text="Select Image", command=self.select_image)
        self.select_image_button.pack()

        self.secret_message_label = Label(root, text="Secret Message:")
        self.secret_message_label.pack()

        self.secret_message_text = Text(root, height=5, width=50)
        self.secret_message_text.pack()

        self.hide_button = Button(root, text="Hide Message", command=self.hide_message)
        self.hide_button.pack()

        self.extract_button = Button(root, text="Extract Message", command=self.extract_message)
        self.extract_button.pack()

        self.refresh_button = Button(root, text="Refresh", command=self.refresh)
        self.refresh_button.pack()

    def select_image(self):
        cover_image_path = filedialog.askopenfilename(title="Select Cover Image")
        if cover_image_path:
            self.cover_image_text.delete("1.0", "end")
            self.cover_image_text.insert("end", cover_image_path)

    def hide_message(self):
        cover_image_path = self.cover_image_text.get("1.0", "end-1c")
        secret_message = self.secret_message_text.get("1.0", "end-1c")

        stego_image_path = filedialog.asksaveasfilename(title="Save Stego Image",
                                                        initialfile="hiddenmsg1.png",
                                                        defaultextension=".png",
                                                        filetypes=(("PNG files", "*.png"), ("All files", "*.*")))
        if stego_image_path:
            secret_image = lsb.hide(cover_image_path, secret_message)
            secret_image.save(stego_image_path)
            print("Stego image saved successfully!")

    def extract_message(self):
        stego_image_path = filedialog.askopenfilename(title="Select Stego Image")

        if stego_image_path:
            secret_message = lsb.reveal(stego_image_path)
            self.secret_message_text.delete("1.0", "end")
            self.secret_message_text.insert("end", secret_message)

    def refresh(self):
        self.cover_image_text.delete("1.0", "end")
        self.secret_message_text.delete("1.0", "end")


if __name__ == "__main__":
    root = Tk()
    root.geometry("400x400")
    steganography_tool = SteganographyTool(root)
    root.mainloop()
