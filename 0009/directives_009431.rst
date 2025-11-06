.. file-id: 9431
.. generated: 2025-11-06T03:45:02.672651Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_7.png
    :alt: icon
    :align: center
    :width: 120px
.. code-block:: yaml

    key: value
.. image:: /images/example_3.png
    :alt: figure
    :align: left
    :width: 120px
.. image:: /images/example_9.png
    :alt: icon
    :align: right
    :width: 75%
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 6

.. image:: /images/example_5.png
    :alt: icon
    :align: left
    :width: 75%
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 8

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 6

.. code-block:: yaml

    key: value
.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 3

.. image:: /images/example_2.png
    :alt: figure
    :align: center
    :width: 240px

.. separator: 2

.. code-block:: python
print('no indent under code-block')

.. separator: 5

.. figure:: /images/fig_11.png
    :align: center
    :width: 120px

    Test only.
.. image:: /images/example_8.png
    :alt: example
    :align: left
    :width: 120px

.. separator: 2

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Heads up

    Curabitur sodales ligula in libero.

.. separator: 7

.. note::

    Curabitur sodales ligula in libero.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 6

.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: Warning

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 8

.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_9.png
    :alt: diagram
    :align: center
    :width: 50%
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_6.png
    :alt: figure
    :align: left
    :width: 120px
.. code-block:: python
print('no indent under code-block')
.. code-block:: json

    { "k": "v" }

.. separator: 4

.. note::

    Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Curabitur sodales ligula in libero.
.. figure:: /images/fig_22.png
    :align: right
    :width: 75%

    Performance case.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/fig_42.png
    :align: center
    :width: 480px

    Caption with *emphasis*.
.. code-block:: json

    { "k": "v" }
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_12.png
    :align: center
