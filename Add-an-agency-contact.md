Agency contacts can be added by updating the data file located in `_data/contacts.yml`.

The format for adding a new agency is:

```
- department: Name of Department
  website: http://www.department.gov/path/to/directory
  officials:
    - name: Individual's Name
      email: email.name@department.gov
      title: Acting Assistant to the Administrator
  contacts:
    - name: Individual's Name
      email: email.name@department.gov
      title: Plain Writing Coordinator
```

More than one official or contact can be added by using the following format:

```
  contacts:
    - name: Individual's Name
      email: email.name@department.gov
      title: Plain Writing Coordinator
    - name: Another Name
      email: another.name@department.gov
      title: Plain Writing Coordinator
```

For `contacts`, if there is only a Department-wide email you can use:

```
  contacts: generic.email@department.gov
```

Lastly, all field expect `department` are optional, so you can omit any fields that are empty:

```
- department: Name of Department
  website: http://www.department.gov/path/to/directory
  contacts: generic.email@department.gov
```

**Note:** The agency contact list will be sorted in alphabetical order automatically when rendered on the page, so the order of contacts in the `_data/contacts.yml` file is not important.