The controllers package is where the controllers go. Inside it's modules there are classes which extend from smserver.stepmania_controller.StepmaniaController. Each of these classes defines a handle method, which has a 'require_login' bool variable and a 'command' variable which define on which command/event(In this case it's always recieving a packet) they happen. These commands are defined in the smutils.smpacket module. The class's handle function is executed on said command. They're called in StepmaniaServer.handle_packet. Typically each controller module contains one said class. 


Here's an example:

```python
class RoomInfoController(StepmaniaController):
    command = smpacket.SMOClientCommand.ROOMINFO
    require_login = True

    def handle(self):
        room = self.session.query(models.Room).filter_by(name=self.packet["room"]).first()
        self.send(room.room_info)
```

When the client asks us to send it the updated info of a room the handle() function will be called. Then we will query to find the room they're asking for and send the info.

