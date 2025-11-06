.. file-id: 43229
.. generated: 2025-11-06T03:45:08.898538Z

Directive Stress Suite
======================

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 2

.. code-block:: python
print('no indent under code-block')
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 8

.. code-block:: yaml

    key: value
.. admonition:: FYI

    Nulla quis sem at nibh elementum imperdiet.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 4

.. image:: /images/example_2.png
    :alt: figure
    :align: right
    :width: 50%
.. code-block:: python
print('no indent under code-block')
.. code-block:: yaml

    key: value

.. separator: 2

.. figure:: /images/fig_64.png
    :align: center
    :width: 480px

    Test only.
.. code-block:: python
print('no indent under code-block')

.. separator: 1

.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_1.png
    :alt: diagram
    :align: center
    :width: 75%
.. admonition:: FYI

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: toml

    a = 1
b = 2
.. image:: /images/example_5.png
    :alt: diagram
    :align: center
    :width: 120px

.. separator: 3

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: toml

    a = 1
b = 2
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_3.png
    :alt: example
    :align: center
    :width: 240px
.. image:: /images/example_4.png
    :alt: icon
    :align: left
    :width: 480px
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_34.png
    :align: center
    :width: 480px

    Performance case.

.. separator: 5

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: rust

    fn main() { println!("hello"); }
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_57.png
    :align: right
    :width: 120px

    Test only.
.. admonition:: FYI

    Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 2

.. image:: /images/example_9.png
    :alt: diagram
    :align: center
    :width: 240px
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 10

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_2.png
    :alt: example
    :align: right
    :width: 75%

.. separator: 5

.. no_such::
    option1: value
   bad_indent_option: oops

