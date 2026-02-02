procedure installation
Cloner le projet ou copier les fichiers dans un dossier local :
git clone <lien-du-projet>
Installer Python 3.9 (si ce n’est pas déjà fait)
Télécharger ici : https://www.python.org/downloads/release/python-3913/
Pendant l’installation, cocher "Add Python to PATH".

Créer un environnement virtuel dans le dossier du projet :
python -m venv venv
Activer l’environnement virtuel :
venv\Scripts\activate
Installer les dépendances nécessaires :
pip install -r requirements.txt
Vérifier que le fichier du modèle existe :
Le fichier emotion_model.h5 doit être placé dans le dossier models/

Lancer le script principal :
python emotion_detector.py


liens vers les docs 
https://www.kaggle.com/models/vinitvyas09/cnn_model_emotion_classification
venv + requiremnts

git
