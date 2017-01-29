Each module(basically, file) inside the models package(read:folder) represents a table in the database. All the model modules should be imported in /models/__init__.py .

Inside each module there's a class which defines the structure of a table. The __tablename__ variable defines the table's name. Each variable containing a Column() value represents a column in the table. 

Example:


`class Ban(schema.Base):`
    `__tablename__ = 'bans'`

    `id         = Column(Integer, primary_key=True)`
    `ip         = Column(String(255))`
    `fixed      = Column(Boolean, default=False)`

    `user_id    = Column(Integer, ForeignKey('users.id'))`
    `user       = relationship("User", back_populates="bans")`

    `room_id    = Column(Integer, ForeignKey('rooms.id', ondelete="SET NULL"))`
    `room       = relationship("Room", back_populates="bans")`

    `end_at     = Column(DateTime)`
    `created_at = Column(DateTime, default=datetime.datetime.now)`
    `updated_at = Column(DateTime, onupdate=datetime.datetime.now)`