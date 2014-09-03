**Step 0**: Before open ChronoChat, make sure `ndnd-tlv`_ is running on your machine.

.. _ndnd-tlv: https://github.com/named-data/ndnd-tlv

If you have installed ChronoChat before, you need to clean up previous configurations

::

   $ rm -rf ~/.chronos

**Step 1**: When you open ChronoChat App, you should see a tray icon as shown below.

.. image:: https://raw.githubusercontent.com/bruinfish/Materials/master/pic/tray-icon-1.png

**Step 2**: If it is your first time of running ChronoChat App, you need to initialize the setting of ChronoChat. Click the tray icon -> select **Settings**:

.. image:: https://raw.githubusercontent.com/bruinfish/Materials/master/pic/setting-action.png

You should see a setting dialog as:

.. image:: https://raw.githubusercontent.com/bruinfish/Materials/master/pic/setting-dialog-1.png

The **Identity** and **nick** in the dialog is created by default. You can specify your own identity (or namespace) and nick name as below. ChronoChat will initialize the other settings for you (such as creating certificate).

.. image:: https://raw.githubusercontent.com/bruinfish/Materials/master/pic/setting-dialog-2.png

Once you have set up your identity and nick, ChronoChat will remember them, you do not have to configure them when you open ChronoChat again.

**Step 3**: Now, you can create a chatroom: click tray icon -> select **Start new chat**.

.. image:: https://raw.githubusercontent.com/bruinfish/Materials/master/pic/start-chat-action.png 

You should see a dialog ask for the name of the chatroom to create:

.. image:: https://raw.githubusercontent.com/bruinfish/Materials/master/pic/start-chat-dialog-1.png

By default, ChronoChat will generate a random name to avoid name conflicts. But you can also change it if you want. For example:

.. image:: https://raw.githubusercontent.com/bruinfish/Materials/master/pic/start-chat-dialog-2.png

You may also notice a checkbox **with security**. **DO NOT** check it if you want to create a chatroom without any security support (security requires more infrastructure supports which do not exist for now).

.. image:: https://raw.githubusercontent.com/bruinfish/Materials/master/pic/start-chat-dialog-3.png

Just click **OK**, and you can chat with others in the chatroom through the chatroom window:

.. image:: https://raw.githubusercontent.com/bruinfish/Materials/master/pic/chat-dialog-2.png

You may see a chatroom window with some warning in red:

.. image:: https://raw.githubusercontent.com/bruinfish/Materials/master/pic/chat-dialog-1.png

The warning means that ChronoChat cannot get a local prefix for routing.
(Note, no connection to the local hub may also cause the problem, to solve this problem, please use command ``ndndc``)
To solve this problem, you can update the local prefix: click tray icon -> select **Update local prefix**.


.. image:: https://raw.githubusercontent.com/bruinfish/Materials/master/pic/update-prefix-action.png