# Welcome to the ReVot wiki!



Reverse Search Engine bot as a service which scraps all websites(using various APIs), fetch and analyze all possible matches for the specific data provided by the user
# Scope 

This application named as “ReVot” is a bot which reverse search all the website, gather the information fetch and analyze all the possible matches for the specific data provided by the user the advantage of this application is to find the Reverse image search is a search engine technology that takes an image file as input query and returns results related to the image. Search engines that offer reverse image capability include Google and TinEye. Practical uses for reverse image search include: Locating the source information for an image.

# Advantages
* It identify the fake people
* Gather the information related to particular image
* Check the Authenticity of the image
* Identify the patent.

# System Requirements:-
* Operating system: Linux VM Server (Ubuntu 18.04-LTS) (Azure Cloud)
* Storage: min. 30 GiB
* Size: Standard D2s v3 (2 vcpus, 8 GiB memory)
* Python3.6, pip, pipenv
* Telegram (Telegram API)
* ssh, paramiko, RDP services
* Bing, Google, Yandex, IQDB, TinEye image search API

# Workflow 
![image](https://github.com/user-attachments/assets/fd127022-81c9-4fd8-845a-9071f8eb9290)


When a user searches the ReVot (@ReVngx_bot) on Telegram, the user will initiate the bot by typing /start or /help. Server will send the instruction to the user informing about the bot. Users will upload any kind of media file (image , sticker, gif, video etc) to the server, and the ssh upload code file will be uploaded to the server. After this command code will perform search and return user specific links for everysearch engine. Users then go and check for further information.
# Source Code
## 1) Config between bot and Vm settings.py
```python
TELEGRAM_API_TOKEN =
'1261335554:AAEaPdqhclx4Ja_s40lIq1frOZz1cWYeY8g'
UPLOADER = {
'uploader': 'reverse_image_search_bot.uploaders.ssh.SSHUploader',
'url': 'YOUR_DOMAIN_FILES_DIR',
'configuration': {
'host': '207.46.226.161',
'user': 'revotadmin',
'password': 'C0sm0s0101010',
'upload_dir': '/home/revotadmin/ReVot/upload_tel/',
'key_filename': '/home/revotadmin/.ssh/id_rsa.pub',
}
}

```

## 2) Code for Collect the user data and Error log
```python
import logging
import os
import sys
from threading import Thread
from telegram import Bot, TelegramError, Update
from telegram.ext import CallbackQueryHandler, CommandHandler, Filters,
MessageHandler, Updater
from . import settings
from .commands import best_match, callback_best_match, gif_image_search,
group_image_reply_search, image_search_link, \
start, sticker_image_search, unknown
logging.basicConfig(format='%(asctime)s - %(name)s - %(levelname)s -
%(message)s', level=logging.INFO)
logger = logging.getLogger(__name__)
def error(bot: Bot, update: Update, error: TelegramError):
logger.warning('Update "%s" caused error "%s"' % (update, error))
def main():
updater = Updater(settings.TELEGRAM_API_TOKEN)
dispatcher = updater.dispatcher
def stop_and_restart():
"""Gracefully stop the Updater and replace the current process with a new
one."""
updater.stop()
os.execl(sys.executable, sys.executable, *sys.argv)
def restart(bot: Bot, update: Update):
update.message.reply_text('Bot is restarting...')
logger.info('Gracefully restarting...')
Thread(target=stop_and_restart).start()
dispatcher.add_handler(CommandHandler("start", start))
dispatcher.add_handler(CommandHandler("help", start))
dispatcher.add_handler(CommandHandler('restart', restart,
filters=Filters.user(username='@c0sm0s0')))
dispatcher.add_handler(CommandHandler('reply_search',
group_image_reply_search))
dispatcher.add_handler(CommandHandler('best_match', best_match,
pass_args=True))
dispatcher.add_handler(CallbackQueryHandler(callback_best_match))
dispatcher.add_handler(MessageHandler(Filters.sticker, sticker_image_search))
dispatcher.add_handler(MessageHandler(Filters.photo, image_search_link))
dispatcher.add_handler(MessageHandler(Filters.video | Filters.document,
gif_image_search))
dispatcher.add_handler(MessageHandler(Filters.command, unknown))
# log all errors
dispatcher.add_error_handler(error)
updater.start_polling()
logger.info('Started bot. Waiting for requests...')
updater.idle()
if __name__ == '__main__':
main()
```

## 3) SSH Connection to VM (file up/down)
```python
import os
from tempfile import NamedTemporaryFile
import paramiko
from .base_uploader import UploaderBase
class SSHUploader(UploaderBase):
"""Upload files to an ssh server via paramiko http://www.paramiko.org/
Attributes:
configuration (:obj:`dict`): Configuration of this uploader
ssh (:obj:`paramiko.client.SSHClient`): Connection to the ssh server
sftp (:obj:`paramiko.sftp_client.SFTPClient`): Connection via sftp to the ssh
server
Args:
configuration (:obj:`dict`): Configuration of this uploader. Must contain these
key: host, user, password,
key_filename, upload_dir, ssh_authentication
connect (:obj:`bool`): If the uploader should directly connect to the server
"""
_mandatory_configuration = {'host': str, 'user': str, 'password': str, 'upload_dir': str}
def __init__(self, configuration: dict, connect: bool = False):
self.ssh = None
self.sftp = None
super().__init__(configuration, connect)
def connect(self):
self.ssh = paramiko.SSHClient()
self.ssh.load_host_keys(os.path.expanduser(os.path.join("~", ".ssh",
"known_hosts")))
if self.configuration.get('key_filename', None):
self.ssh.connect(self.configuration['host'],
username=self.configuration['user'],
password=self.configuration['password'],
key_filename=self.configuration['key_filename'])
else:
self.ssh.connect(self.configuration['host'],
username=self.configuration['user'],
password=self.configuration['password'])
self.sftp = self.ssh.open_sftp()
def close(self):
self.sftp.close()
self.ssh.close()
def upload(self, file, filename: str = None, upload_dir: str = None):
"""Upload file to the ssh server
Args:
file: Path to file on file system or a file like object
filename (:obj:`str`): Filename on the server. This is mandatory if your file is a
file like object.
upload_dir (:obj:`str`): Upload directory on server. Joins with the
configurations upload_dir
"""
is_file_object = bool(getattr(file, 'read', False))
if is_file_object:
if filename is None:
raise ValueError('filename must be set when file is a file like object')
with NamedTemporaryFile(delete=False) as new_file:
file.seek(0)
new_file.write(file.read())
real_file = new_file.name
filename = filename
else:
real_file = file
filename = filename or os.path.basename(real_file)
upload_dir = os.path.join(self.configuration['upload_dir'], upload_dir) if
upload_dir else \
self.configuration['upload_dir']
upload_path = os.path.join(upload_dir, filename)
self.sftp.put(real_file, upload_path)
if is_file_object:
os.unlink(real_file)
```

## 4) This is the main code
```python
from reverse_image_search_bot import bot
if __name__ == '__main__':
   bot.main()
```

