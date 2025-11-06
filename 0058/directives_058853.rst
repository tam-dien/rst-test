.. file-id: 58853
.. generated: 2025-11-06T03:45:11.923484Z

Directive Stress Suite
======================

.. code-block:: python
print('no indent under code-block')
.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 10

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: python

    print('hello')
.. code-block:: text

    console.log("hello")
.. admonition:: FYI

    Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 2

.. image:: /images/example_2.png
    :alt: figure
    :align: center
    :width: 50%

.. separator: 10

.. admonition:: Important

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 6

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Curabitur sodales ligula in libero.
Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 3

.. image:: /images/example_4.png
    :alt: diagram
    :align: left
    :width: 50%
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_7.png
    :alt: figure
    :align: right
    :width: 75%
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Nulla quis sem at nibh elementum imperdiet.

.. separator: 10

.. code-block:: bash

    echo hello
.. admonition:: FYI

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 10

.. code-block:: rust

    fn main() { println!("hello"); }
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.

.. separator: 3

.. admonition:: Important

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: toml

    a = 1
b = 2

.. separator: 7

.. code-block:: toml

    a = 1
b = 2
.. image:: /images/example_3.png
    :alt: example
    :align: right
    :width: 75%
.. admonition:: Important

    Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: Important

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: python

    print('hello')
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 10

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 1

.. image:: /images/example_8.png
    :alt: diagram
    :align: right
    :width: 120px
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_34.png
    :align: center
    :width: 75%

    Test only.

.. separator: 5

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 2

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 1

.. code-block:: python
print('no indent under code-block')

.. separator: 6

.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python
print('no indent under code-block')
