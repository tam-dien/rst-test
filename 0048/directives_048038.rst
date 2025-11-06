.. file-id: 48038
.. generated: 2025-11-06T03:45:09.774813Z

Directive Stress Suite
======================

.. code-block:: python
print('no indent under code-block')
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 3

.. code-block:: rust

    fn main() { println!("hello"); }
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 2

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')

.. separator: 9

.. code-block:: python
print('no indent under code-block')
.. code-block:: json

    { "k": "v" }
.. code-block:: toml

    a = 1
b = 2
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_7.png
    :alt: icon
    :align: right
    :width: 50%

.. separator: 9

.. figure:: /images/fig_35.png
    :align: left
    :width: 75%

    Test only.
.. note::

    Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 5

.. admonition:: Important

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: text

    console.log("hello")
.. image:: /images/example_1.png
    :alt: icon
    :align: right
    :width: 480px

.. separator: 3

.. admonition:: Warning

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: FYI

    Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.
.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. admonition:: Warning

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: python
print('no indent under code-block')
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Important

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 9

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')
.. code-block:: python
print('no indent under code-block')
.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: toml

    a = 1
b = 2
.. code-block:: bash

    echo hello
.. image:: /images/example_5.png
    :alt: diagram
    :align: right
    :width: 240px
.. code-block:: text

    console.log("hello")
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: rust

    fn main() { println!("hello"); }
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 9

.. figure:: /images/fig_14.png
    :align: right
    :width: 75%

    Test only.

.. separator: 1

.. code-block:: rust

    fn main() { println!("hello"); }
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

