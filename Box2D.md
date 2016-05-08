Basic physics concepts
* mass
* force
* torque
* impulses

Core Concepts
* shape วัตถุที่นำมาคำนวน circle หรือ polygon
* rigid body
* fixture
* constraint
* contact constraint
* joint
* joint limit
* joint motor
* world
* solver
* continuous collision

Modules
* Common
* Collision
* Dynamics

Units
* meters-kilogram-second (MKS) units.
* moving shapes between 0.1 and 10 meters.
* uses radians for angles.

Workd
* gravity vector
    b2Vec2 gravity(0.0f, -10.0f);
    b2World world(gravity);
* ground box
    * Define a body with position, damping, etc.
        b2BodyDef groundBodyDef;
        groundBodyDef.position.Set(0.0f, -10.0f);
    * Use the world object to create the body.
        b2Body* groundBody = world.CreateBody(&groundBodyDef);
    * Define fixtures with a shape, friction, density, etc.
        b2PolygonShape groundBox;
        groundBox.SetAsBox(50.0f, 10.0f);
    * Create fixtures on the body.
        groundBody->CreateFixture(&groundBox, 0.0f);