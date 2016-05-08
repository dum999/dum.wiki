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

Shapes
* Circle Shapes

        b2CircleShape circle;
        circle.m_p.Set(2.0f, 3.0f);
        circle.m_radius = 0.5f;

* Polygon Shapes

        // This defines a triangle in CCW order.
        b2Vec2 vertices[3];
        vertices[0].Set(0.0f, 0.0f);
        vertices[1].Set(1.0f, 0.0f);
        vertices[2].Set(0.0f, 1.0f);
        int32 count = 3;
        b2PolygonShape polygon;
        polygon.Set(vertices, count);

        //boxes
        void SetAsBox(float32 hx, float32 hy);
        void SetAsBox(float32 hx, float32 hy, const b2Vec2& center, float32 angle);

* Edge Shapes

        // This an edge shape.
        b2Vec2 v1(0.0f, 0.0f);
        b2Vec2 v2(1.0f, 0.0f);
        b2EdgeShape edge;
        edge.Set(v1, v2);

        // This is an edge shape with ghost vertices.
        b2Vec2 v0(1.7f, 0.0f);
        b2Vec2 v1(1.0f, 0.25f);
        b2Vec2 v2(0.0f, 0.0f);
        b2Vec2 v3(-1.7f, 0.4f);
        b2EdgeShape edge;
        edge.Set(v1, v2);
        edge.m_hasVertex0 = true;
        edge.m_hasVertex3 = true;
        edge.m_vertex0 = v0;
        edge.m_vertex3 = v3;

* Chain Shapes

        // This a chain shape with isolated vertices
        b2Vec2 vs[4];
        vs[0].Set(1.7f, 0.0f);
        vs[1].Set(1.0f, 0.25f);
        vs[2].Set(0.0f, 0.0f);
        vs[3].Set(-1.7f, 0.4f);
        b2ChainShape chain;
        chain.CreateChain(vs, 4);

        // Install ghost vertices
        chain.SetPrevVertex(b2Vec2(3.0f, 1.0f));
        chain.SetNextVertex(b2Vec2(-2.0f, 0.0f));

        // Create a loop. The first and last vertices are connected.
        b2ChainShape chain;
        chain.CreateLoop(vs, 4);

