## EDITED FILES:

- hello.html
- _form.html.erb
- _todo.html.erb
- todos_controller.rb
- routes.rb


I added the following:

all of the code in hello.html


_form.html.erb : 
```
    <div>
        <%= form.label :due_date %>
        <%= form.date_field :due_date %>
    </div>

    <div>
        <%= form.label :done %>
        <%= form.check_box :done %>
    </div>
```


_todo.html.erb :

```
  <p>
    <strong>Due date:</strong>
    <%= todo.due_date %>
  </p>

  <p>
    <strong>Done:</strong>
    <%= todo.done ? "Yes" : "No" %>
  </p>
```


todos_controller.rb :

I edited these to avoid a syntax error:
```
    # Use callbacks to share common setup or constraints between actions.
    def set_todo
    #   @todo = Todo.find(params.expect(:id))
        @todo = Todo.find(params[:id])

    end

    # Only allow a list of trusted parameters through.
    def todo_params
    #   params.expect(todo: [ :description ])
        params.require(:todo).permit(:description, :due_date, :done)

    end
```


and to routes.rb :
```
  get '/hello', to: 'todos#hello'
  root "todos#index"
  get '/new_todo', to: 'todos#new'
```


And of course we had to add due_date and done variables to the sqlite db.

It wasn't clear what else had to be done for this assignment, but that's all that was needed to implement the 'done' checkbox properly.



## LINK TO DEPLOYED APPLICATION 