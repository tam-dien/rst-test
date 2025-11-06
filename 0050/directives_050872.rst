.. file-id: 50872
.. generated: 2025-11-06T03:45:10.271051Z

Directive Stress Suite
======================

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_2.png
    :alt: example
    :align: center
    :width: 480px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_1.png
    :alt: figure
    :align: right
    :width: 240px

.. separator: 5

.. code-block:: python

    print('hello')
.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/fig_10.png
    :align: center
    :width: 240px

    Demo figure.

.. separator: 7

.. figure:: /images/fig_41.png
    :align: center
    :width: 75%

    Sample caption.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python
print('no indent under code-block')

.. separator: 5

.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Curabitur sodales ligula in libero.

.. separator: 4

.. note::

    Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/example_5.png
    :alt: figure
    :align: center
    :width: 50%
.. image:: /images/example_4.png
    :alt: figure
    :align: left
    :width: 480px
.. figure:: /images/fig_83.png
    :align: right
    :width: 120px

    Test only.
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 6

.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 3

.. admonition:: Warning

    Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 3

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Warning

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: toml

    a = 1
b = 2

.. separator: 3

.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 7

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: python
print('no indent under code-block')

.. separator: 6

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_5.png
    :alt: example
    :align: right
    :width: 75%
.. admonition:: Note

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/example_8.png
    :alt: figure
    :align: center
    :width: 75%
.. code-block:: python

    print('hello')
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: toml

    a = 1
b = 2
.. code-block:: rust

    fn main() { println!("hello"); }
.. note::

    Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Fusce nec tellus sed augue semper porta.
