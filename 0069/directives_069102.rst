.. file-id: 69102
.. generated: 2025-11-06T03:45:14.383743Z

Directive Stress Suite
======================

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_4.png
    :alt: figure
    :align: center
    :width: 120px

.. separator: 3

.. admonition:: Heads up

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: python
print('no indent under code-block')
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 1

.. code-block:: bash

    echo hello
.. code-block:: toml

    a = 1
b = 2
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 10

.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/example_7.png
    :alt: diagram
    :align: right
    :width: 120px
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Fusce nec tellus sed augue semper porta.
Fusce nec tellus sed augue semper porta.
.. figure:: /images/fig_89.png
    :align: right
    :width: 480px

    Caption with *emphasis*.
.. code-block:: rust

    fn main() { println!("hello"); }
.. image:: /images/example_1.png
    :alt: diagram
    :align: left
    :width: 120px

.. separator: 3

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_90.png
    :align: right
    :width: 480px

    Test only.
.. figure:: /images/fig_68.png
    :align: center
    :width: 120px

    Test only.
.. code-block:: toml

    a = 1
b = 2
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: python

    print('hello')
.. figure:: /images/fig_48.png
    :align: center
    :width: 120px

    Test only.

.. separator: 4

.. image:: /images/example_7.png
    :alt: diagram
    :align: left
    :width: 240px
.. admonition:: Important

    Nulla quis sem at nibh elementum imperdiet.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: json

    { "k": "v" }
.. figure:: /images/fig_19.png
    :align: left
    :width: 120px

    Caption with *emphasis*.
.. code-block:: python

    print('hello')
.. figure:: /images/fig_31.png
    :align: left
    :width: 480px

    Test only.
.. note::

    Nulla quis sem at nibh elementum imperdiet.

.. separator: 4

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 4

.. figure:: /images/fig_55.png
    :align: left
    :width: 75%

    Caption with :code:`inline`.
.. code-block:: python
print('no indent under code-block')
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 2

.. code-block:: bash

    echo hello
.. image:: /images/example_2.png
    :alt: diagram
    :align: right
    :width: 240px

.. separator: 1

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: python
print('no indent under code-block')
