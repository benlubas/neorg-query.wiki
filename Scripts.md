_Some simple scripts to automate system tasks._

---

<details>
<summary> Allows you to select a file belonging to a specific category. </summary>

This very simple script uses two telescope pickers; first pick the category and then the note you want to open.

```lua
local pickers = require "telescope.pickers"
local finders = require "telescope.finders"
local conf = require("telescope.config").values
local actions = require "telescope.actions"
local action_state = require "telescope.actions.state"

local nq = require "neorg_query.api"

function Pick_category(callback)
  local categories = {}

  nq.all_categories(function(results)
    categories = results

    pickers
      .new({}, {
        prompt_title = "Categories",
        finder = finders.new_table {
          results = categories,
          entry_maker = function(entry)
            return {
              value = entry,
              display = entry,
              ordinal = entry,
            }
          end,
        },
        sorter = conf.generic_sorter {},
        attach_mappings = function(_, map)
          map("i", "<CR>", function(bufnr)
            local selection = action_state.get_selected_entry()
            actions.close(bufnr)
            callback(selection)
          end)
          return true
        end,
      })
      :find()
  end)
end

function Pick_note_by_category(category)
  nq.category_query({ category.value }, function(results)
    local items = {}

    for _, note in ipairs(results) do
      local title = note.title
      local path = note.path

      table.insert(items, {
        title = title,
        path = path,
      })
    end

    pickers
      .new({}, {
        prompt_title = "Notes from " .. category.value,
        finder = finders.new_table {
          results = items,
          entry_maker = function(entry)
            return {
              value = entry.path,
              display = entry.title,
              ordinal = entry.title,
            }
          end,
        },
        sorter = conf.generic_sorter {},
        attach_mappings = function(_, map)
          map("i", "<CR>", function(bufnr)
            local selection = action_state.get_selected_entry()
            actions.close(bufnr)
            vim.cmd("edit " .. vim.fn.fnameescape(selection.value))
          end)
          return true
        end,
      })
      :find()
  end)
end
```

Details:

This script mainly uses two Neorg-query inner functions:

- To list all the categories:

```lua
require "neorg_query.api".all_categories()
```

- To list notes within a category:

```lua
require "neorg_query.api".category_query()
```
</details>