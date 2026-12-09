# Ex.No: 10 – Implementation of 3D Game Using AI Movement Behaviours
## Date: 09-12-2026
## Reg No: 212224240175

## AIM
To develop a 3D game using Unity Engine in which a Player is controlled by keyboard inputs and an AI Bot automatically escapes from the moving Player using the Evade AI technique and NavMeshAgent navigation.
## ALGORITHM
1. Start the Unity application and create a new 3D project.
2. Create a 3D Plane as the ground.
3. Create two Capsule GameObjects and name them Player and Bot.
4. Add the Drive.cs script to the Player to control its movement using W, A, S and D keys.
5. Add the NavMeshAgent component to the Bot to enable automatic navigation.
6. Create the Bot.cs script and implement the Seek, Flee, Pursue and Evade behaviours.
7. Add the NavMeshSurface component to the ground and bake the NavMesh.
8. Assign the Player GameObject to the Target field of the Bot script.
9. Check whether the Player is moving using keyboard input.
10. If the Player is moving, execute the Evade behaviour to make the Bot escape.
11. If the Player is not moving, keep the Bot stationary.
12. Run the game and observe the AI Bot's movement.

## program:
drive.cs

```c#

using UnityEngine;

public class Drive : MonoBehaviour
{
    public float currentSpeed = 5f;
    public Vector3 movement;

    void Update()
    {
        float h = 0f;
        float v = 0f;

        if (Input.GetKey(KeyCode.W))
            v = 1f;

        if (Input.GetKey(KeyCode.S))
            v = -1f;

        if (Input.GetKey(KeyCode.A))
            h = -1f;

        if (Input.GetKey(KeyCode.D))
            h = 1f;

        movement = new Vector3(h, 0, v);

        transform.Translate(
            movement.normalized * currentSpeed *
            Time.deltaTime,
            Space.World
        );
    }
}


```
Bot.cs

```c#

using UnityEngine;
using UnityEngine.AI;

public class Bot : MonoBehaviour
{
    NavMeshAgent agent;
    public GameObject target;
    Drive ds;

    void Start()
    {
        agent = GetComponent<NavMeshAgent>();
        ds = target.GetComponent<Drive>();
    }

    void Seek(Vector3 location)
    {
        agent.SetDestination(location);
    }

    void Flee(Vector3 location)
    {
        Vector3 fleeVector =
            location - transform.position;

        agent.SetDestination(
            transform.position - fleeVector
        );
    }

    void Pursue()
    {
        Vector3 targetDir =
            target.transform.position - transform.position;

        float relativeHeading = Vector3.Angle(
            transform.forward,
            transform.TransformVector(target.transform.forward)
        );

        float toTarget = Vector3.Angle(
            transform.forward,
            transform.TransformVector(targetDir)
        );

        if ((toTarget > 90 && relativeHeading < 20) ||
            ds.currentSpeed < 0.01f)
        {
            Seek(target.transform.position);
            return;
        }

        float lookAhead = targetDir.magnitude /
            Mathf.Max(agent.speed + ds.currentSpeed, 0.01f);

        Seek(target.transform.position +
             target.transform.forward * lookAhead);
    }

    void Evade()
    {
        Vector3 targetDir =
            target.transform.position - transform.position;

        float lookAhead = targetDir.magnitude /
            Mathf.Max(agent.speed + ds.currentSpeed, 0.01f);

        Flee(target.transform.position +
             target.transform.forward * lookAhead);
    }

    void Update()
    {
        if (ds.movement.magnitude > 0.01f)
        {
            Evade();
        }
        else
        {
            agent.ResetPath();
        }
    }
}

```

## Output

<img width="1920" height="1200" alt="Screenshot (204)" src="https://github.com/user-attachments/assets/3b810252-fd47-42d4-ac84-1928b7d86f56" />


<img width="1920" height="1200" alt="Screenshot (203)" src="https://github.com/user-attachments/assets/03df85ea-d486-4692-bb5c-aa896ba49c29" />


## Result
Thus, the 3D game was successfully developed using Unity with Evade AI behaviour.


