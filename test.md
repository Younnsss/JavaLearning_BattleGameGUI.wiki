## Trombinoscope

```http
  GET /users
```

#### Retourne la liste d’utilisateur qui suivent le critère demandé

| Parameter  | Description                |
| :-------- | :------------------------- |
| `name` | nom, prénom, surnom de l’utilisateur. Il faut donc chercher dans PLUSIEURS champs dans la db |
| `ue[]` | UEs de l’utilisateur. Pour être renvoyé, l’utilisateur doit avoir toutes ces ues |
| `id` | numéro UTT |
| `still_here` | (NON IMPLEMENTE) : true ou false, est-ce que l’utilisateur cherché est toujours à l’UTT ? |
| `branch` | La branche de l’utilisateur telle que renvoyée par l’API (ING TC, ING RT, …) |
| `filiere` | La filière de l’utilisateur telle que renvoyée par l’API (ATM, TNQ, …) |
| `semester` | Le numéro du semestre |
| `phone` | Le numéro de téléphone |
| `mail` | L’email personnel de l’utilisateur |
| `is_student` | true ou false. Est-ce que l’utilisateur est un étudiant ou un employé/enseignant |
| `page` | Le numéro de la page a renvoyer (page = 1 : on renvoie les x premiers résultats ; page = 2 : on renvoie les résultats x+1 à 2*x) |

#### Get item

```http
  GET /api/items/${id}
```

| Parameter | Type     | Description                       |
| :-------- | :------- | :-------------------------------- |
| `id`      | `string` | **Required**. Id of item to fetch |

#### add(num1, num2)

Takes two numbers and returns the sum.