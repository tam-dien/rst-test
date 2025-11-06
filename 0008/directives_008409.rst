.. file-id: 8409
.. generated: 2025-11-06T03:45:02.477794Z

Directive Stress Suite
======================

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 3

.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 1

.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_39.png
    :align: left
    :width: 75%

    Demo figure.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 4

.. code-block:: bash

    echo hello
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: FYI

    Fusce nec tellus sed augue semper porta.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: text

    console.log("hello")
.. code-block:: json

    { "k": "v" }

.. separator: 2

.. admonition:: Note

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 10

.. admonition:: Important

    Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/fig_33.png
    :align: center
    :width: 240px

    Test only.

.. separator: 8

.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: FYI

    Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 2

.. code-block:: bash

    echo hello

.. separator: 1

.. code-block:: python
print('no indent under code-block')

.. separator: 7

.. code-block:: text

    console.log("hello")
.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_7.png
    :alt: figure
    :align: left
    :width: 480px
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_27.png
    :align: center
    :width: 240px

    Test only.
.. note::

    Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/fig_58.png
    :align: right
    :width: 120px

    Caption with *emphasis*.
.. image:: /images/example_2.png
    :alt: icon
    :align: center
    :width: 480px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Fusce nec tellus sed augue semper porta.
.. admonition:: Note

    Fusce nec tellus sed augue semper porta.

.. separator: 3

.. code-block:: bash

    echo hello
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 8

.. figure:: /images/fig_40.png
    :align: left
    :width: 240px

    Demo figure.

.. separator: 8

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 7

.. note::

    Duis sagittis ipsum. Praesent mauris.
.. code-block:: json

    { "k": "v" }
.. figure:: /images/fig_68.png
