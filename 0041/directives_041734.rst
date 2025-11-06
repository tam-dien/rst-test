.. file-id: 41734
.. generated: 2025-11-06T03:45:08.607799Z

Directive Stress Suite
======================

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 6

.. code-block:: python
print('no indent under code-block')
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_2.png
    :alt: diagram
    :align: right
    :width: 240px
.. figure:: /images/fig_66.png
    :align: right
    :width: 120px

    Test only.
.. figure:: /images/fig_14.png
    :align: left
    :width: 75%

    Demo figure.

.. separator: 6

.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_35.png
    :align: center
    :width: 240px

    Performance case.
.. image:: /images/example_7.png
    :alt: diagram
    :align: center
    :width: 50%
.. admonition:: Warning

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.

.. separator: 7

.. figure:: /images/fig_80.png
    :align: right
    :width: 240px

    Test only.
.. admonition:: Important

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: yaml

    key: value
.. admonition:: Important

    Curabitur sodales ligula in libero.
Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: bash

    echo hello
.. image:: /images/example_5.png
    :alt: figure
    :align: left
    :width: 75%
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_5.png
    :alt: example
    :align: center
    :width: 240px

.. separator: 2

.. figure:: /images/fig_92.png
    :align: center
    :width: 480px

    Caption with *emphasis*.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_7.png
    :alt: figure
    :align: right
    :width: 240px
.. code-block:: rust

    fn main() { println!("hello"); }
.. image:: /images/example_4.png
    :alt: icon
    :align: left
    :width: 240px
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 3

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_61.png
    :align: right
    :width: 240px

    Caption with :code:`inline`.
.. image:: /images/example_3.png
    :alt: diagram
    :align: center
    :width: 240px
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')

.. separator: 7

.. figure:: /images/fig_30.png
    :align: right
    :width: 120px

    Test only.

.. separator: 7

.. figure:: /images/fig_24.png
    :align: left
    :width: 480px

    Caption with :code:`inline`.

.. separator: 2

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 7

.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.
.. code-block:: toml

    a = 1
b = 2
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 7
