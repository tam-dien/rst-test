.. file-id: 58299
.. generated: 2025-11-06T03:45:11.723759Z

Directive Stress Suite
======================

.. note::

    Duis sagittis ipsum. Praesent mauris.
.. admonition:: Note

    Fusce nec tellus sed augue semper porta.

.. separator: 3

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_4.png
    :alt: example
    :align: left
    :width: 50%
.. image:: /images/example_4.png
    :alt: icon
    :align: center
    :width: 120px
.. figure:: /images/fig_90.png
    :align: center
    :width: 480px

    Performance case.
.. code-block:: yaml

    key: value
.. code-block:: rust

    fn main() { println!("hello"); }
.. image:: /images/example_6.png
    :alt: example
    :align: center
    :width: 240px
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 1

.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 2

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 3

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 5

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 4

.. note::

    Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: json

    { "k": "v" }
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: Warning

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. admonition:: Heads up

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/fig_73.png
    :align: left
    :width: 120px

    Demo figure.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: python
print('no indent under code-block')
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Heads up

    Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: rust

    fn main() { println!("hello"); }
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Fusce nec tellus sed augue semper porta.
.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: python
print('no indent under code-block')

.. separator: 7

.. image:: /images/example_2.png
    :alt: icon
    :align: center
    :width: 480px
.. bad123::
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
.. image:: /images/example_3.png
    :alt: diagram
    :align: left
    :width: 75%
.. image:: /images/example_6.png
    :alt: figure
    :align: center
    :width: 75%

.. separator: 6

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: yaml
