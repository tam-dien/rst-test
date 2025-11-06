.. file-id: 39274
.. generated: 2025-11-06T03:45:08.141539Z

Directive Stress Suite
======================

.. code-block:: python

    print('hello')
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: yaml

    key: value

.. separator: 7

.. image:: /images/example_9.png
    :alt: figure
    :align: left
    :width: 240px
.. image:: /images/example_6.png
    :alt: diagram
    :align: right
    :width: 480px
.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: yaml

    key: value

.. separator: 7

.. code-block:: toml

    a = 1
b = 2
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 9

.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 7

.. figure:: /images/fig_65.png
    :align: center
    :width: 120px

    Test only.

.. separator: 2

.. image:: /images/example_4.png
    :alt: figure
    :align: left
    :width: 50%
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_4.png
    :alt: figure
    :align: left
    :width: 50%

.. separator: 7

.. note::

    Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/fig_19.png
    :align: right
    :width: 50%

    Performance case.
.. image:: /images/example_8.png
    :alt: figure
    :align: right
    :width: 75%
.. image:: /images/example_5.png
    :alt: diagram
    :align: right
    :width: 50%
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 6

.. note::

    Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_2.png
    :alt: diagram
    :align: center
    :width: 75%
.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
.. note::

    Duis sagittis ipsum. Praesent mauris.

.. separator: 2

.. admonition:: Heads up

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Curabitur sodales ligula in libero.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
.. admonition:: Important

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 1

.. code-block:: rust

    fn main() { println!("hello"); }
.. figure:: /images/fig_92.png
    :align: left
    :width: 240px

    Demo figure.
.. image:: /images/example_2.png
    :alt: icon
    :align: right
    :width: 120px
.. figure:: /images/fig_26.png
    :align: center
    :width: 480px

    Performance case.

.. separator: 3

.. image:: /images/example_8.png
    :alt: figure
    :align: right
    :width: 75%
.. code-block:: python
print('no indent under code-block')

.. separator: 7

.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_52.png
    :align: right
    :width: 240px

    Test only.
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
