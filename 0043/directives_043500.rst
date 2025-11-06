.. file-id: 43500
.. generated: 2025-11-06T03:45:08.945437Z

Directive Stress Suite
======================

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: toml

    a = 1
b = 2
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: bash

    echo hello
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 10

.. admonition:: Note

    Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.
.. code-block:: json

    { "k": "v" }
.. code-block:: python
print('no indent under code-block')
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 6

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: python

    print('hello')
.. code-block:: bash

    echo hello
.. code-block:: python
print('no indent under code-block')
.. code-block:: toml

    a = 1
b = 2

.. separator: 10

.. admonition:: Heads up

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Important

    Curabitur sodales ligula in libero.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 9

.. note::

    Nulla quis sem at nibh elementum imperdiet.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: Important

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 10

.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Warning

    Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Warning

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: rust

    fn main() { println!("hello"); }
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/fig_12.png
    :align: right
    :width: 240px

    Caption with :code:`inline`.
.. admonition:: Heads up

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python

    print('hello')
.. figure:: /images/fig_20.png
    :align: right
    :width: 480px

    Test only.

.. separator: 1

.. admonition:: Heads up

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: Warning

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/fig_76.png
    :align: left
    :width: 50%

    Caption with :code:`inline`.
.. image:: /images/example_2.png
    :alt: figure
    :align: left
