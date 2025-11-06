.. file-id: 16994
.. generated: 2025-11-06T03:45:04.053526Z

Directive Stress Suite
======================

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_2.png
    :alt: example
    :align: left
    :width: 120px
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: bash

    echo hello
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_33.png
    :align: center
    :width: 480px

    Caption with :code:`inline`.
.. code-block:: rust

    fn main() { println!("hello"); }
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.
.. figure:: /images/fig_69.png
    :align: center
    :width: 480px

    Performance case.
.. code-block:: text

    console.log("hello")
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/fig_12.png
    :align: left
    :width: 480px

    Performance case.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 5

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')
.. code-block:: toml

    a = 1
b = 2

.. separator: 2

.. code-block:: rust

    fn main() { println!("hello"); }
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: text

    console.log("hello")
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_28.png
    :align: center
    :width: 75%

    Test only.
.. code-block:: toml

    a = 1
b = 2
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.
.. code-block:: python
print('no indent under code-block')
.. note::

    Fusce nec tellus sed augue semper porta.
.. admonition:: Warning

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Fusce nec tellus sed augue semper porta.
.. code-block:: json

    { "k": "v" }

.. separator: 10

.. image:: /images/example_2.png
    :alt: figure
    :align: right
    :width: 75%
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Note

    Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_9.png
    :alt: icon
    :align: center
    :width: 50%

.. separator: 3

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_1.png
    :alt: figure
    :align: center
    :width: 480px
.. image:: /images/example_9.png
    :alt: icon
    :align: left
    :width: 480px
.. figure:: /images/fig_28.png
    :align: left
    :width: 120px

    Performance case.
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 3

.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
