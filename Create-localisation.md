You can now customize the component's language by providing your own `.resx` files.

To create a localisation:
1. Copy one of the existing `.resx` files from the project directory.
2. Name your file following this format: `Dropzone.<LCID>.resx`  
   You can find the list of LCID numbers [here](https://wiki.freepascal.org/Language_Codes).
![image](https://github.com/user-attachments/assets/7713dd20-fb83-4975-be2f-731bc812d3b8)

3. Edit the `<value></value>` tags with translations in your target language.

   ![Example of resx edit](https://github.com/user-attachments/assets/ba4fa3ae-8678-48fb-83d7-ec4c228be9c8)

4. Add your new `.resx` file to the `./strings` folder:

   ![Dropzone strings folder](https://github.com/user-attachments/assets/980c8dec-11c2-4b2f-8b07-aefb5a9a2231)

Rebuild the project and deploy it to Dataverse as a managed solution.

Your custom localisation will be automatically loaded based on the user's language settings in Dynamics.

