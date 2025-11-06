.. file-id: 65728
.. generated: 2025-11-06T03:45:13.665033Z

Directive Stress Suite
======================

.. code-block:: json

    { "k": "v" }
.. code-block:: python
print('no indent under code-block')
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.

.. separator: 4

.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_1.png
    :alt: figure
    :align: left
    :width: 240px
.. image:: /images/example_1.png
    :alt: diagram
    :align: left
    :width: 120px
.. figure:: /images/fig_10.png
    :align: left
    :width: 50%

    Caption with :code:`inline`.
.. figure:: /images/fig_92.png
    :align: center
    :width: 50%

    Caption with :code:`inline`.
.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_4.png
    :alt: icon
    :align: right
    :width: 240px
.. code-block:: rust

    fn main() { println!("hello"); }
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Heads up

    Curabitur sodales ligula in libero.
Curabitur sodales ligula in libero.
Curabitur sodales ligula in libero.
.. figure:: /images/fig_14.png
    :align: center
    :width: 120px

    Test only.
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/fig_50.png
    :align: left
    :width: 120px

    Caption with :code:`inline`.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_5.png
    :alt: figure
    :align: left
    :width: 75%

.. separator: 6

.. note::

    Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: yaml

    key: value

.. separator: 1

.. admonition:: FYI

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 6

.. code-block:: python
print('no indent under code-block')

.. separator: 7

.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 6

.. admonition:: Note

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: Heads up

    Duis sagittis ipsum. Praesent mauris.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Heads up

    Curabitur sodales ligula in libero.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.
.. image:: /images/example_2.png
    :alt: figure
    :align: left
    :width: 240px
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Note

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_9.png
    :alt: icon
    :align: right
    :width: 75%

.. separator: 1

.. admonition:: Warning

    Fusce nec tellus sed augue semper porta.
.. code-block:: toml

    a = 1
b = 2
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 7

.. image:: /images/y.png
