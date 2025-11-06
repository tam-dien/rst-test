.. file-id: 15350
.. generated: 2025-11-06T03:45:03.731288Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: yaml

    key: value
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 3

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 7

.. admonition:: Heads up

    Duis sagittis ipsum. Praesent mauris.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')
.. code-block:: text

    console.log("hello")
.. figure:: /images/fig_45.png
    :align: right
    :width: 50%

    Caption with *emphasis*.

.. separator: 8

.. code-block:: rust

    fn main() { println!("hello"); }
.. figure:: /images/fig_21.png
    :align: center
    :width: 480px

    Caption with *emphasis*.
.. note::

    Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/fig_78.png
    :align: left
    :width: 240px

    Caption with *emphasis*.
.. figure:: /images/fig_31.png
    :align: left
    :width: 50%

    Test only.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.
.. code-block:: python
print('no indent under code-block')
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/fig_71.png
    :align: left
    :width: 120px

    Demo figure.
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: python

    print('hello')
.. figure:: /images/fig_85.png
    :align: right
    :width: 50%

    Caption with *emphasis*.
.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: Note

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/fig_41.png
    :align: left
    :width: 480px

    Caption with :code:`inline`.
.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: bash

    echo hello
.. code-block:: toml

    a = 1
b = 2

.. separator: 2

.. figure:: /images/fig_30.png
    :align: right
    :width: 75%

    Caption with *emphasis*.
.. code-block:: python
print('no indent under code-block')
.. admonition:: FYI

    Nulla quis sem at nibh elementum imperdiet.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Curabitur sodales ligula in libero.
.. figure:: /images/fig_41.png
    :align: left
    :width: 480px

    Caption with :code:`inline`.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_1.png
    :alt: diagram
    :align: right
    :width: 50%
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::

    Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.

.. separator: 2

.. note::

    Nulla quis sem at nibh elementum imperdiet.
.. code-block:: python
print('no indent under code-block')
.. code-block:: yaml

    key: value

.. separator: 9
