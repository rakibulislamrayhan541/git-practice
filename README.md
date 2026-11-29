<!DOCTYPE html>
<html>
<head>
  <title>Simple To-Do App</title>
  <style>
    body { font-family: sans-serif; max-width: 400px; margin: 50px auto; text-align: center; }
    input { padding: 10px; width: 70%; font-size: 16px; }
    button { padding: 10px; font-size: 16px; cursor: pointer; }
    ul { list-style: none; padding: 0; margin-top: 20px; }
    li { background: #f4f4f4; margin: 8px 0; padding: 10px; display: flex; justify-content: space-between; cursor: pointer; }
    .done { text-decoration: line-through; color: gray; }
  </style>
</head>
<body>

  <h2>My To-Do List</h2>
  <input type="text" id="taskInput" placeholder="নতুন কাজ লিখুন...">
  <button onclick="addTask()">Add</button>
  <ul id="taskList"></ul>

  <script>
    function addTask() {
      const input = document.getElementById('taskInput');
      if (input.value.trim() === '') return; 

      const li = document.createElement('li');
      li.innerHTML = `<span onclick="this.classList.toggle('done')">${input.value}</span> 
                      <button onclick="this.parentElement.remove()" style="padding:2px 6px; color:red;">X</button>`;

      document.getElementById('taskList').appendChild(li);
      input.value = ''; 
    }
  </script>

</body>
</html>