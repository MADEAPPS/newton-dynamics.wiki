# FAQ

## General questions

### Q: Is there a MAC / LINUX version of Newton?
Yes, both MAC and LINUX version are now available for download from the [Newton homepage](http://www.newtondynamics.com/).

### Q: What languages are supported, where do I get headers?
The SDK only includes a header for C/C++ and it should work with Visual Studio 6.0 and up.

### Q: Can I manually dynamically move an otherwise static TriMesh without having objects sink through it?
Sometimes you may wish to move portions of static game world for creating elevators, trains and other special animations.

If you want to move an immobile object (mass = 0), then you need to: 
* set it's velocity using NewtonBodySetVelocity()
* every frame, manually use NewtonBodySetMatrix() to move the body's position according to its velocity
* every frame, wake up all objects within this body's AABB using NewtonWorldForEachBodyInAABBDo() or NewtonWorldGetFirst/NextBody() and NewtonBodySetSleepState()
```
(psuedo-code)
game loop
{
    if body has 0 mass and NewtonBodyGetVelocity(body) != vec3(0, 0, 0)
        mat4 position = NewtonBodyGetMatrix(body)
        position.translate(NewtonBodyGetVelocity(body) * deltaTime)
        NewtonBodySetMatrix(body, position)

        vec3 min, max = NewtonCollisionCalculateAABB(body.collision, position)
        for each body in AABB(min, max) do // can be done via NewtonWorldForEachBodyInAABBDo(), for example
            NewtonBodySetSleepState(body, 0)
}
```

Now dynamic objects will react properly to any immobile mesh that is 'manually' moving (even if it's a tree collision). You can also use this technique to set the position of a body (not via velocity, forces or joints) and make other bodies react properly - simply move it as such, and set the velocity to the vector (newPosition - oldPosition). Then perform the rest of the operations above. 

If it's not an immobile object, simply use NewtonBodySetVelocity() or NewtonBodyAddImpulse() to give the body a velocity. 

## Newton SDK - specific questions

...TBD...