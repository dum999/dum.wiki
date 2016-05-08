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

Hello World
* Gravity vector

        b2Vec2 gravity(0.0f, -10.0f);
        b2World world(gravity);

* Ground box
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

* Dynamic Body
    * Define a body with position

            b2BodyDef bodyDef;
            bodyDef.type = b2_dynamicBody;
            bodyDef.position.Set(0.0f, 4.0f);

    * Use the world object to create the body.

            b2Body* body = world.CreateBody(&bodyDef);

    * Define fixtures with a shape

            b2PolygonShape dynamicBox;
            dynamicBox.SetAsBox(1.0f, 1.0f);
            b2FixtureDef fixtureDef;
            fixtureDef.shape = &dynamicBox;
            fixtureDef.density = 1.0f;
            fixtureDef.friction = 0.3f;

    * Create fixtures on the body.

            body->CreateFixture(&fixtureDef);

* Simulating the World

        float32 timeStep = 1.0f / 60.0f;
        int32 velocityIterations = 6; //Max 8
        int32 positionIterations = 2; //Max 3
        for (int32 i = 0; i < 60; ++i)
        {
            world.Step(timeStep, velocityIterations, positionIterations);
            b2Vec2 position = body->GetPosition();
            float32 angle = body->GetAngle();
            printf("%4.2f %4.2f %4.2f\n", position.x, position.y, angle);
        }