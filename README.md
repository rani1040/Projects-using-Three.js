# Projects-using-Three.js
# Introduction to Three.js

### 1. Creating a 2D Website

If we want to create a 2D website, we can use HTML and CSS.

- HTML helps us structure the website.
- CSS helps us style and position different elements.

Using HTML and CSS, we can add images, text, labels, videos, buttons and many other elements to our website.

### 2. Creating a 3D Website

Now, let's say we want to create a 3D website where we can display three-dimensional objects such as cubes, spheres and other models.

Can we create 3D effects using only HTML and CSS?

Yes, CSS supports basic 3D transformations. However, if we want to create advanced 3D graphics and interactive 3D environments, we need additional technologies.

One such technology is **WebGL**.

### 3. What is WebGL?

WebGL stands for Web Graphics Library.

It is a JavaScript API that allows us to render 2D and 3D graphics directly inside a web browser using the computer's GPU.

However, working directly with WebGL can be quite complex.

Why?

Because we need to understand concepts such as:
- Vertices and coordinates
- Arrays and buffers
- Shaders
- Vectors and matrices
- Mathematical transformations

For example, even creating a simple 3D cube using raw WebGL requires several steps, including defining its vertices, writing shaders and managing transformations.

This can be difficult for beginners.

### 4. What is Three.js?

So, to make 3D development easier, we have a JavaScript library called **Three.js**.

Three.js is built on top of WebGL and provides ready-made classes, functions and tools that simplify the process of creating 3D graphics.

With Three.js:
- We can create 3D objects easily.
- We don't need to write low-level WebGL code manually.
- Many mathematical calculations are handled internally.

  # Introduction to Three.js – Basic Concepts

## 1. What is Three.js?

Three.js is an open-source JavaScript 3D library built on top of WebGL.

It makes it easier to create and display 3D graphics in a web browser without writing all the complex, low-level WebGL code manually.

We can use Three.js to create:
- 3D objects such as cubes, spheres and cylinders.
- Interactive 3D environments.
- 3D animations.
- Product visualizations.
- 3D websites and games.

## 2. Understanding Three.js Through a Movie Analogy

To understand how Three.js works, let's imagine that we are directing a movie.

If we want to create a movie, what things do we need?

1. **A Set:** A place where we arrange everything.
2. **Actors:** People who perform in the movie.
3. **Camera:** To capture the scenes.
4. **Projector:** To display the movie.
5. **Screen (पर्दा):** Where the audience watches the movie.

Similarly, when creating a 3D environment using Three.js, we need different components that perform similar roles.

However, Three.js uses specific technical names for these components.

## 3. Movie Concepts vs Three.js Concepts

| Movie concept | Three.js terminology |
|---|---|
| Movie Set | Scene |
| Actors / Objects | Mesh |
| Camera | Camera |
| Projector | Renderer |
| Movie Screen | Canvas |

Let's understand each component in detail.

### A. Scene – The Movie Set

In a movie, we need a set where we arrange actors, furniture and other objects.

Similarly, in Three.js, we have a **Scene**.

- A Scene is the container that holds the objects and elements of our 3D world.
- We can add meshes, cameras, lights and other 3D elements to it.
- It represents the environment that we want to create.

For example, if we want to create a room in 3D, the room's objects, furniture and lights can be added to the Scene.

### B. Mesh – The Actors / 3D Objects

In a movie, actors perform different actions.

Similarly, in Three.js, we use **Meshes** to represent visible 3D objects.

A Mesh is created using two main components:

**1. Geometry – Defines the Shape**

Geometry defines the shape and structure of a 3D object.

Examples:
- BoxGeometry – Creates a cube or rectangular box.
- SphereGeometry – Creates a sphere.
- ConeGeometry – Creates a cone.
- CylinderGeometry – Creates a cylinder.
- TorusGeometry – Creates a doughnut-shaped object.

In simple words, Geometry decides what shape our 3D object will have.

**2. Material – Defines the Appearance**

Material defines how the surface of a 3D object looks.

It controls properties such as:
- Colour
- Texture
- Shininess
- Roughness
- Metalness
- Transparency

For example, if we create a cube:
- Geometry defines its cube shape.
- Material decides whether it looks red, blue, wooden or metallic.

**Remember:**

Mesh = Geometry + Material

A Mesh combines geometry and material to create a visible 3D object.

### C. Camera – The Movie Camera

In a movie, we use a camera to capture a particular scene.

Similarly, Three.js uses a **Camera** to view our 3D world.

- It determines what part of the Scene is visible.
- It controls the viewing angle and perspective.
- It determines how objects appear from the viewer's position.

Three.js provides different types of cameras. One commonly used camera is the PerspectiveCamera.

### D. Renderer – The Projector

In a movie theatre, a projector displays the
- We can add lighting, materials, textures, animations and camera controls.

**In simple words:** Three.js makes it easier for developers to create 3D websites without having to manage all the complexities of WebGL themselves.
