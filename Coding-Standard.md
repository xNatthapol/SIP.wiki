## Coding style guidlines
1. Google Docstring Format:
    ```python
    def docstring_style(age: int, name: str = 'Stringy'):
        """_summary_

        Args:
            age (int): _description_
            name (str): _description_. Defaults to 'Stringy'.

        Raises:
            AssertionError: _description_

        Returns:
            _type_: _description_
        """
        if a < 15:
            raise AssertionError('Child grooming?')

        return name
    ```
2. Imports should usually be on separate lines and having order:

    ```python
    # Standard library imports
    import os
    from datetime import datetime

    # Third-party imports
    from django.shortcuts import render
    from django.http import HttpResponse
    from django.contrib.auth.models import User

    # Local application/library specific imports
    from myapp.models import MyModel
    from myapp.views import my_view_function

    ```   
3. Indentation: `4 spaces` per indentation level (or using `Tab`)

4. Naming Conventions:
    - Avoid `l`, `O`, `I` as a single character variable
    - Class naming with CapWord `ClassName`
    - function naming with lowercase, with words separated by underscores as necessary `function_number(a, b)`
    - Constant variable naming with all uppercase `THIS_IS_CONSTANTS`
5. Style Checker:
    - `flake8`
    - `pylint`